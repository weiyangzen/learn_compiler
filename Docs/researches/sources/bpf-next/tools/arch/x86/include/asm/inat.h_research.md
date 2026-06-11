# Research: sources/bpf-next/tools/arch/x86/include/asm/inat.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/inat.h`
- Declares the x86 instruction-attribute encoding used by the decoder and generated opcode tables. Important pieces are prefix IDs (`INAT_PFX_*`), bitfield layout (`INAT_*_OFFS/BITS/MASK`), attribute flags (`INAT_MODRM`, `INAT_FORCE64`, `INAT_VEXONLY`, `INAT_EVEXONLY`, etc.), and lookup APIs like `inat_get_opcode_attribute()`.
- Depends on `inat_types.h`; integrates with generated `inat-tables.c` and `insn.c`. The inline helpers are the supported interface because the underlying bit layout is explicitly unstable. Study this file together with the AWK generator and `lib/inat.c`; risk is bypassing helpers and hard-coding raw masks.
