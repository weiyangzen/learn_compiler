# Research: sources/bpf-next/arch/arm/vdso/vdso.S

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vdso/vdso.S`
- Embeds the built `vdso.so` blob into the kernel image between page-aligned `vdso_start`/`vdso_end` symbols in a read-only-after-init section.
- Its role is packaging, not logic. Study note: `.incbin` ties runtime delivery directly to the build artifact, so alignment and section placement are the key details.
