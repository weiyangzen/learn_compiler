# Research: sources/binutils-gdb/include/elf/microblaze.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/microblaze.h`
- Purpose: MicroBlaze relocation definitions, including absolute/PC-relative forms, GOT/PLT/dynamic relocs, and TLS families.
- Important symbols: `RO_SDA_ANCHOR_NAME` and `RW_SDA_ANCHOR_NAME` encode the canonical linker-visible SDA base symbols; `SHF_MICROBLAZE_NOREAD` extends section semantics.
- Risks/study notes: The presence of SDA anchors means small-data handling is part of ABI, not a backend-only convention. Several relocs are text-vs-GOT specific (`TEXTREL_*`, `GOTOFF_*`), so code generation must match exact storage domain.
