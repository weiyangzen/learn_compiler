# Research: sources/bpf-next/tools/testing/selftests/clone3/clone3_clear_sighand.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/clone3_clear_sighand.c`
Purpose: exercises `CLONE_CLEAR_SIGHAND` semantics and mutual exclusion with `CLONE_SIGHAND`. Important symbols: `nop_handler()`, `wait_for_pid()`, and `test_clone3_clear_sighand()` which first expects failure for conflicting flags, then installs `SIGUSR1`/`SIGUSR2` handlers and verifies child dispositions reset to `SIG_DFL`. Dependencies: `clone3_selftests.h`, signal APIs, and standard kselftest result helpers. Integration role: focused regression test for a specific clone3 flag pair and signal-table reset behavior. Risks: the parent process mutates its own signal handlers as part of setup; test assumes child inherits then clears them. Study notes: validation is done from inside the child with `sigaction(signo, NULL, &act)` rather than by external observation.
