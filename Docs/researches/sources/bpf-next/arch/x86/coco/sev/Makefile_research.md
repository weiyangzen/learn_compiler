# Research: sources/bpf-next/arch/x86/coco/sev/Makefile

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/coco/sev/Makefile`
Build rules for SEV runtime support objects (`core.o`, `noinstr.o`, `vc-handle.o`, `svsm.o`) with sanitizers/GCOV selectively disabled for `noinstr.o`. Its role is mostly build hygiene for sensitive low-level code that must not be instrumented.
