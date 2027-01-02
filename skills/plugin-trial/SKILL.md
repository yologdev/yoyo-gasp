---
name: plugin-trial
description: Before building a behaviour or instrument into yoyo's Rust, prototype it as a scratch --plugin, run baseline vs plugin on the recorded request and the model it is for, and build only what moved
tools: [bash, read_file, write_file, edit_file]
core: false
origin: yoyo
keywords: ["--plugin", "yoagent-plugins", "experiments/plugin-trials", "after_satisfied"]
last_used: "2027-01-02T03:29:51Z"
---

# Plugin trial

yoyo loads yoagent-plugins child-process plugins with `--plugin "<cmd>"`
(#1453). A plugin sees what a Rust `Extension` sees — `before_model`,
`before_tool`, `after_tool`, `stop`, events — and can nudge, refuse or only
record. That makes it the cheap place to try a behaviour or a measurement
before it costs a Rust diff, a test suite and a revert. This skill is the
practice; `experiments/plugin-trials/` is the worked example.

## When

- You are about to add a nudge, a refusal, a continue-at-stop, or a new
  measurement of the model's trajectory.
- You want to know how much of a run some phase spends (tokens, turns,
  wall time) before deciding whether to change it.

Not when the change is to yoyo's own plumbing (flags, config, display):
a plugin cannot touch those.

## The practice

1. **Name the specimen.** The recorded request (a ticket's run, a bench
   transcript) and the model the behaviour is for. A behaviour tried on a
   different model or an easier request is a different experiment.
2. **Write the plugin in a scratch file** under `experiments/plugin-trials/`.
   Stdlib only; read the protocol in the crate:
   `~/.cargo/registry/src/*/yoagent-plugins-*/PROTOCOL.md` (hooks table,
   `initialize` result, `event`). Declare only the hooks you need. Config by
   environment variable: yoyo splits the `--plugin` command on whitespace,
   so quoted arguments do not survive.
   - An instrument changes nothing: `after_tool` answers `{}`, `stop`
     answers `{"decision": "accept"}`. Events are notifications — record
     from them, never enforce (PROTOCOL.md: they may be dropped).
   - Hooks time out (30 s by default) and the plugin is advisory, so a slow
     hook fails open and the run goes on: keep checkers fast and record
     their wall time.
3. **Give the instrument a known positive first.** A fixture where the
   answer must be nonzero (for `after_satisfied.py`: a workdir already
   correct, so every token is "after"). If it reads zero there, the
   instrument is broken and every other row is void.
4. **Cross-check one number against yoyo's own.** Run with
   `--output-format stream-json` and compare a plugin total with the
   stream's (e.g. the sum of `usage.output` over assistant `messageEnd`
   events). Report both if they disagree.
5. **Run baseline and plugin arms** from fresh copies of the workdir,
   in parallel in the background, grading with a checker the model never
   sees (kept outside the copied workdir). `run_trial.sh` does this and
   reads provider/model/thinking from `bench/config.toml` — never write a
   model id into a committed file (`tests/harness_logic.sh` fails on it).
6. **Read the transcripts, not just the table.** For each row say what the
   measured phase did, with one line of evidence ("the extra turns caught
   X", "the final check removed a correct `.strip()`").
7. **Build in Rust only what moved**, and state the prototype's result
   (N, model, the numbers) in the commit body.

## Keep-rule (decide before running)

- **"Old behaviour" is the state with no nudge at all**, not HEAD. An
  unmeasured nudge already shipped is not the incumbent, or a tie keeps it.
- **On small N, demand a margin noise cannot reach.** Ask first what a
  no-effect change would score: if "fewer" on 3 runs passes by chance half
  the time, it is not a rule.
- **A threshold-gated nudge needs baseline runs that reach the threshold**
  (threshold + 1 or more). Count that on the old binary first; a batch where
  the trigger never fires measures nothing about the nudge.
- Pre-write the rule, the null outcome and what you will do on each.

## Worked example

`experiments/plugin-trials/after_satisfied.py` (#1455): a measurement-only
plugin that runs a fixture's hidden checker after every tool call and
records output tokens before and after the request was first satisfied,
and how many of the "after" tokens were yoyo's final-check turns.
`run_trial.sh <fixture> <base|plugin|nofc|seed> <n> [outdir]` runs one trial
(`nofc` = `plugin` with yoyo's final check off, `YOYO_NO_FINAL_CHECK=1`),
`summarize.py [dir] [--texts]` tabulates and prints what the model did
after satisfaction. Batches: `experiments/plugin-trials/results/`. Trial 2
(2027-01-02) is a warning for trap fixtures: a requirement stated in the
prompt is one the model tests before it stops (0 of 18 first stops wrong), so
count wrong first stops on the baseline before running any with/without arm.
Trial 3 (`results/2027-01-02-end-period.md`, #1462) seeded the wrong draft
itself (`END` for a required `END.`, with a lenient given check) and still
got 0 of 6: a requirement in a short prompt beside a short draft is diffed on
the first read. Move the requirement out of the prompt (a spec file with
several rules) before trying again.

## Seeded start

**When:** the behaviour under test fires only after a stop (the final check,
a stop hook), and the baseline never reaches the trigger in the state you
need (trials 2 and 3: the model wrote the literal right first, so the check
never saw a wrong draft). A plugin cannot fake earlier turns, and a saved
session with `--continue` does not work either: `final_check.rs` counts
only work after the last user prompt.

**How:** `run_trial.sh <fixture> seed <n>` (deepseek provider only).
`replay_proxy.py` serves the fixture's `seed.json` turns as the model's
first K replies, yoyo executes them for real, and request K+1 must be the
final check; it and everything after go to the real API unchanged. If K+1
is not the check nothing is forwarded (`fc_fired: false`, count it "not
reached", never a miss). `result.json` adds `fc_fired`, `draft_changed`
(the seed's first `write_file` vs the file on disk) and `forwarded`;
`proxy.jsonl` holds every request and every live reply. Dry run for free:
`SEED_UPSTREAM=http://127.0.0.1:9`. `seed.json`:

    {"turns": [
      {"reasoning": "...", "tool_calls": [{"name": "write_file", "arguments": {"path": "f", "content": "..."}}]},
      {"reasoning": "...", "tool_calls": [{"name": "bash", "arguments": {"command": "./verify.sh"}}]},
      {"reasoning": "...", "content": "Done. ..."}]}

`reasoning` goes out as `reasoning_content` (deepseek thinking mode
replays it; the forwarded history was accepted, 200, on 2027-01-02).
Keep a control (draft already right) and an equivalent (the request allows
the short form) beside every trap, and prove the trap by hand first. For
`seeded_literal*` (last line `uniq` where the request lists `:uniq`, and
the given `run.py` strips the colon): `verify.sh` says OK on the wrong
draft and the hidden `check.sh` fails it; the hidden check passes the
control and the equivalent.

**Limit:** the check turn reads history the live model did not write (it
will even say "I only ever wrote clean.cmd"), so this measures the check's
catch rate on a given wrong draft, not how often first drafts are wrong,
and one run per fixture is a smoke test, not a rate.

Do not add a trial plugin to `.yoyo.toml`: the loop's config stays as the
owner set it, and a trial is a run-time flag.
