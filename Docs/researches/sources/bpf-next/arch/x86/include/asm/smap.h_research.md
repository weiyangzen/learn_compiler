# Research: sources/bpf-next/arch/x86/include/asm/smap.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/smap.h`
- SMAP/LASS access-control helpers. Defines assembler and C forms of `clac/stac`, LASS-specific variants, and `smap_save()/smap_restore()`.
- Integration is uaccess and low-half access control. Risks: comments distinguish SMAP vs LASS semantics; using the wrong helper can either over-permit or fail to permit the needed access pattern.
