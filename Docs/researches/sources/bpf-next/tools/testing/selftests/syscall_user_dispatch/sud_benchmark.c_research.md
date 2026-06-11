# Research: sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/sud_benchmark.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/sud_benchmark.c`
Purpose: benchmark and smoke-test the `PR_SET_SYSCALL_USER_DISPATCH` mechanism, including SIGSYS interception overhead. Important symbols/config: fallback prctl constants, `MAGIC_SYSCALL_1`, optional `TEST_BLOCKED_RETURN`, global selector macros, calibration loop (`CALIBRATION_STEP`, `CALIBRATE_TO_SECS`), and `handle_sigsys()` which counts trapped vs native calls. Dependencies/integration: uses `prctl`, `sigaction`, raw `syscall()`, `sysinfo()`, architecture-specific assembly labels for the dispatcher window on x86_64, and stdout/stderr reporting. Risks/study notes: signal handler intentionally does nontrivial control-flow tricks; architecture support is partial by design, and blocked-return behavior is only enabled where trampoline knowledge exists.
