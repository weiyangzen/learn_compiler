# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/vdso.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/vdso.h`
- Purpose/keys: VDSO common header exposing `VVAR_SIZE`.
- Deps/role: shared by VDSO code and build system.
- Risks/notes: size depends on generic `VDSO_NR_PAGES` and `PAGE_SHIFT`, so ABI changes if either changes.
