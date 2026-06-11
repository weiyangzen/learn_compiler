# Research: sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test.c`
- Purpose: x86 ptrace selftest for instruction breakpoints, watchpoints, and trap handling in the `do_debug()` path.
- Important symbols: `set_breakpoint_addr()` and `toggle_breakpoint()` directly manipulate debug registers through `PTRACE_POKEUSER`; `trigger_tests()` is the traced child’s access generator; `check_success()` synchronizes parent/child progress through the shared `nr_tests` and `trapped` globals.
- Dependencies: x86 `struct user.u_debugreg[]` layout, `ptrace`, signals, and `kselftest`.
- Integration role: validates kernel delivery of SIGTRAP for local/global execution breakpoints, write/read-write watchpoints, `icebp`, and `int3`.
- Risks: very architecture- and ABI-specific; uses parent/child shared address assumptions under fork/ptrace; weak error recovery in some ptrace failure paths (`exit(-1)`).
- Study notes: the `nr_tests` counter is the key synchronization device preventing false positives when parent and child get out of step.
