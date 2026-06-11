# Research: sources/bpf-next/arch/x86/boot/cpuflags.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/cpuflags.c`
Collects early CPU feature bits into global `cpu`/`cpu_vendor`, using `has_fpu()`, `has_eflag()`, and raw `cpuid`/`cpuid_count()` to populate selected `NCAPINTS` words. It is the low-level data supplier for `cpucheck.c`; study notes are the one-time `loaded_flags` caching and the intentionally partial population of feature words relevant to early boot decisions.
