# Research: sources/bpf-next/tools/tracing/rtla/tests/engine.sh

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/tests/engine.sh`
- Purpose: common shell harness for rtla tests, with TAP-like output, osnoise state reset, command execution, timeout control, and output matching.
- Important symbols/config: `test_begin()/test_end()` manage counting and rerun with `TEST_COUNT`; `reset_osnoise()` restores tracefs `osnoise` defaults and removes dangling instances; `check()` runs a command, captures combined output, checks exit code plus expected/unexpected regexes; `check_with_osnoise_options()` pre-seeds tracefs options to test whether rtla resets them.
- Dependencies/integration: assumes writable `/sys/kernel/tracing`, presence of `stdbuf`, `timeout`, `col`, Bash, and an `rtla` binary in `RTLA` or `./rtla`; intended for sourced use by individual test scripts.
- Risks/study notes: heavy reliance on `eval` means argument quoting matters; `reset_osnoise()` hardcodes instance names and osnoise defaults copied from kernel code, so kernel-side changes can desynchronize tests.
