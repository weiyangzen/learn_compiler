# Research: sources/binutils-gdb/include/elf/mcore.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/mcore.h`
- Purpose: Small MCore ABI header: relocation enum plus `SHF_MCORE_NOREAD` section flag.
- Dependencies/integration: Uses only `elf/reloc-macros.h`; it is a thin numeric contract layer for MCore backends.
- Risks/study notes: Header guard is `_ELF_MORE_H`, which looks like a typo for MCORE and could confuse maintainers. The file is intentionally sparse, so any higher-level behavior must come from backend code, not assumed from this header.
