# Research: sources/bpf-next/arch/alpha/include/asm/asm-prototypes.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/asm-prototypes.h`
- Purpose: central Alpha asm/C prototype aggregation for exported low-level helpers.
- Important symbols/config: includes checksum/console/page/string/uaccess headers and declares division/remainder helpers like `__divl`, `__divq`, `__udiv_qrnnd`.
- Dependencies: `asm-generic/asm-prototypes.h` plus Alpha headers.
- Integration role: provides prototypes needed by module versioning and generic code that references arch assembly routines.
- Risks: missing or mismatched prototypes here can produce incorrect modversion signatures or implicit-declaration mismatches for assembly helpers.
- Study notes: because Alpha selects `HAVE_ASM_MODVERSIONS`, prototype visibility matters beyond compile hygiene.
