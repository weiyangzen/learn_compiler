# Research: sources/bpf-next/arch/x86/entry/vdso/common/vgetcpu.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/common/vgetcpu.c`
- Purpose and key symbols: trivial vDSO `getcpu` implementation; `__vdso_getcpu` calls `vdso_read_cpunode` and returns `0`, with a weak alias `getcpu`.
- Dependencies, integration, risks, study notes: uses `vdso/processor.h` helpers and is shared by 32/64/x32 wrappers; low risk, mostly ABI/export surface.
