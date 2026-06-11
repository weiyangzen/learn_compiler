# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/vgetcpu.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vgetcpu.c`
- Purpose and key symbols: 32-bit wrapper that includes `common/vgetcpu.c`.
- Dependencies, integration, risks, study notes: the implementation is shared; this file exists to compile/export it in the 32-bit image.
