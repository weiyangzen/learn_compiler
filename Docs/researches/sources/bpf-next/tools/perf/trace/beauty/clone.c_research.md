# Research: sources/bpf-next/tools/perf/trace/beauty/clone.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/clone.c`
Purpose: formats `clone(2)` flags and adjusts argument masking/return formatting based on selected clone features. Important symbols are local `clone__scnprintf_flags`, generated `clone_flags_array.c`, and `syscall_arg__scnprintf_clone_flags`; dependencies include `sched.h` clone constants and `arg->mask` semantics from `beauty.h`. Study note: this formatter is not purely presentational, because it hides unused clone arguments (`parent_tidptr`, `child_tidptr`, `tls`) according to the flag bits.
