# Research: sources/bpf-next/arch/x86/um/vdso/vdso.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/vdso/vdso.S`
Purpose: embeds the built `vdso.so` into kernel init data as `vdso_start`..`vdso_end`. Integration role: transport object copied into a page at boot by `vma.c`. Risks/study notes: build-path coupling is strict.
