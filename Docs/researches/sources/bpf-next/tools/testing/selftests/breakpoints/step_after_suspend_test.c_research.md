# Research: sources/bpf-next/tools/testing/selftests/breakpoints/step_after_suspend_test.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/breakpoints/step_after_suspend_test.c`
- Purpose: validates `PTRACE_SINGLESTEP` behavior after suspend/resume, per CPU.
- Important symbols: `run_test()` does the traced-child lifecycle and checks `SIGSTOP -> SINGLESTEP -> SIGTRAP -> CONT -> exit`; `suspend()` arms a `CLOCK_BOOTTIME_ALARM` timer, writes `"mem"` to `/sys/power/state`, and verifies `/sys/power/suspend_stats/success` increased.
- Dependencies: ptrace, CPU affinity APIs, timerfd alarm clocks, sysfs power management, root privileges for suspend.
- Integration role: regression test for debug state surviving suspend transitions; `-n` skips the actual suspend to isolate the ptrace path.
- Risks: highly environment-dependent, root-required, and interacts with system power state; failures may reflect platform policy rather than kernel ptrace bugs.
- Study notes: the per-CPU loop matters because debug/singlestep state can be CPU-local on some implementations.
