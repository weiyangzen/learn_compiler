# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-hwbreak.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-hwbreak.c`
Purpose: validates perf and ptrace watchpoints interacting on the same or adjacent instructions, especially before-execute vs after-execute semantics. Important symbols/config: raw ptrace syscall wrappers, perf watchpoint setup, `same_watch_addr_test()`, `perf_then_ptrace_test()`, and precise PC management with `ptrace_getreg_pc()/ptrace_setreg_pc()`. Integration role: high-value semantic regression test for two breakpoint subsystems coexisting. Risks/study notes: requires at least two data watchpoints for the second scenario and is very sensitive to exact instruction addresses from the asm helper.
