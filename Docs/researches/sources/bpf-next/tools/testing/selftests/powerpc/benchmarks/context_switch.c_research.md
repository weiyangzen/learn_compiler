# Research: sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/context_switch.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/context_switch.c`
Purpose: benchmark context-switch rates using pipe ping-pong, `sched_yield()`, or a userspace futex mutex, with threads or processes pinned to CPUs. Important symbols are the `actions` vtable, `touch()` feature toggles (`vdso`, FP, Altivec, vector), signal-driven per-second reporting, and the small futex mutex built on `__atomic_*` plus `SYS_futex`. Integration is standalone benchmarking with `utils.h` for CPU selection/HWCAP checks; risks are dependence on scheduling behavior, process-group-wide termination via `kill(0, SIGUSR1)`, and possible benchmark distortion from the optional register-touch work.
