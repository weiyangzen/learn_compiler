# Research: sources/binutils-gdb/gas/config/tc-mcore.h

Source group: `group-000187-0d209a20bbb3`
Grouped report: `Docs/researches/groups/group-000187-0d209a20bbb3_research.md`

## `sources/binutils-gdb/gas/config/tc-mcore.h`
- **Purpose:** Target header connecting the M*Core backend to GAS core behavior for both ELF and COFF configurations.
- **Key configuration:** Sets target arch to `bfd_arch_mcore`, default endianness initializer to little-endian (`TARGET_BYTES_BIG_ENDIAN 0`), enables local `Nf`/`Nb` labels, optional `.lcomm` alignment, and declares the target-specific relax table and `md_finish`.
- **Format selection:** `TARGET_FORMAT` is chosen by object format and `target_big_endian`, yielding `elf32-mcore-{big,little}` or `pe-mcore-{big,little}`.
- **Integration hooks:** Exposes `md_pcrel_from_section`, `tc_gen_reloc`, `mcore_md_finish`, and, for ELF, `TC_FORCE_RELOCATION`, `tc_fix_adjustable`, and `MD_APPLY_SYM_VALUE(FIX) 0`.
- **Object-format split:** COFF gets a small per-symbol extension (`struct mcore_tc_sy`) and optional forced relocation for `BFD_RELOC_RVA`; ELF disables external-symbol override concerns with `EXTERN_FORCE_RELOC 0`.
- **Dependencies:** Includes `write.h` for `fixS`, matching the relocation and fix-adjustability APIs implemented in `tc-mcore.c`.
- **Risks / study notes:** This header is mostly policy. The important part is how it changes relocation behavior between ELF and COFF: emitted relocations, symbol adjustability, and target format strings are all decided here, so backend behavior must be read with these macro branches in mind.
