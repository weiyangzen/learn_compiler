# Research: sources/bpf-next/tools/perf/tests/bp_signal.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/bp_signal.c`
- Purpose: stress-tests breakpoint/watchpoint overflow signaling, including nested signal delivery and RF/EFLAGS handling on x86-style debug exceptions.
- Important symbols/config: three events (`fd1`, `fd2`, `fd3`) cover breakpoint-on-test-function, breakpoint-on-signal-handler, and watchpoint-on-variable; custom x86_64 asm `__test_function` forces code and data traps on one instruction.
- Dependencies/integration: uses async signal delivery configured via `fcntl(F_SETSIG/F_SETOWN)` and `PERF_EVENT_IOC_ENABLE/DISABLE`; counts are validated by reading event fds.
- Risks/study notes: signal handlers call `ioctl`, which is not async-signal-safe but is intentional for this test; behavior is highly architecture/exception-model dependent and guarded by `BP_SIGNAL_IS_SUPPORTED`.
