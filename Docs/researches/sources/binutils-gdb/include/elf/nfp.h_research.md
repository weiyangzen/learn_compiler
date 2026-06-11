# Research: sources/binutils-gdb/include/elf/nfp.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/nfp.h`
- Purpose: NFP-specific ELF extensions: custom file types, chip-family `e_flags`, section types/flags/info encodings, init-register data structures, and two relocation enums (`nfp3200` and generic `nfp`).
- Dependencies/integration: Includes `bfd.h`, `elf/common.h`, `elf/reloc-macros.h`, and `<stdint.h>`; unlike most headers here, it defines structured loader-facing metadata (`Elf_Nfp_InitRegEntry`, `Elf_Nfp_MeConfig`).
- Risks/study notes: Section `sh_flags` and `sh_info` upper/lower bitfields carry substantial semantics, so generic ELF tooling can easily lose meaning if it treats them opaquely. There are two architecture families with overlapping but distinct CPP target IDs and relocation enums.
