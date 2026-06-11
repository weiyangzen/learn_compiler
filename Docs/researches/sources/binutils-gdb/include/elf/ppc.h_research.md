# Research: sources/binutils-gdb/include/elf/ppc.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/ppc.h`
- Purpose: 32-bit PowerPC ELF ABI header with core relocations, TLS families, embedded-ABI relocs, VLE relocs, GNU extensions, dynamic tags, flags, and object attributes.
- Important config: `IS_PPC_TLS_RELOC`, `DT_PPC_GOT`, `DT_PPC_OPT`, `EF_PPC_EMB`, `PF_PPC_VLE`, `SHF_PPC_VLE`, and GNU attribute tags (`Tag_GNU_Power_ABI_*`) are key integration points.
- Risks/study notes: Some relocs are explicitly internal-only when `RELOC_MACROS_GEN_FUNC` is not set (`R_PPC_RELAX*`, `R_PPC_16DX_HA`), so generated readelf name tables and compiled enums intentionally differ. VLE adds section- and relocation-level mode distinctions that generic PPC handling can miss.
