# Research: sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test_arm64.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/breakpoints/breakpoint_test_arm64.c`
- Purpose: arm64 hardware watchpoint selftest focused on byte-select behavior for different access sizes and offsets.
- Important symbols: `set_watchpoint()` programs `NT_ARM_HW_WATCH` via `PTRACE_SETREGSET`; `run_test()` forks a traced child, installs one watchpoint, resumes, and verifies `SIGTRAP` with `TRAP_HWBKPT`; `child()` performs aligned writes of sizes 1..32 bytes.
- Dependencies: arm64 ptrace regset ABI, `struct user_hwdebug_state`, `TRAP_HWBKPT`.
- Integration role: covers both matching and non-matching offset cases, including negative offsets, with a fixed test plan of 213 cases.
- Risks: hardware support varies; `errno == EIO` is treated as “not supported” but the code still prints a generic failure line afterward; timing relies on `alarm(3)` to catch hangs.
- Study notes: this file is about address-byte-mask correctness, not generic breakpoint coverage.
