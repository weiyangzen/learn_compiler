# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fsession_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fsession_test.c`
Purpose: functional tests for the `fsession` trampoline mode covering entry/exit dual invocation, return visibility, function IP, and per-session cookie storage. Important symbols are many result globals, `bpf_session_is_return()`, `bpf_session_cookie()`, and mixed `fsession`, `fentry`, and `fexit` programs; integration is ABI/runtime validation of session-stateful tracing, with study notes on cookie persistence across entry/exit.
