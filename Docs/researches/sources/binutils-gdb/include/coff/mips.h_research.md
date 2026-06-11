# Research: sources/binutils-gdb/include/coff/mips.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/mips.h`
- Purpose and integration: MIPS ECOFF target header. It defines MIPS-specific optional header, packed relocation encoding, stab aliases, and the external debug-record layouts used by ECOFF swap/debug code.
- Important symbols and risks: `MIPS_ECOFF_BADMAG`, `struct external_reloc` with packed `r_bits`, `RELOC_BITS*` masks, `MIPS_R_*` relocations, and MIPS-specific `hdr_ext`/`fdr_ext`/`pdr_ext`/`sym_ext`/`ext_ext`/`opt_ext`. The packed relocation encoding is subtle, and `MIPS_R_PCREL16` is documented as internal-only, so consumers should not treat it as a normal file-format relocation.
