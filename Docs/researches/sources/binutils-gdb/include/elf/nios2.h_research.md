# Research: sources/binutils-gdb/include/elf/nios2.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/nios2.h`
- Purpose: Nios II relocation table with shared R1/R2 relocs, R2-only compressed/alternate encodings, TLS/dynamic relocs, section flag `SHF_NIOS2_GPREL`, dynamic tag `DT_NIOS2_GP`, and architecture `e_flags`.
- Important note: The comment says relocation order must match `elf_nios2_howto_table_rel` lookup order, making enum ordering—not just numbering—a contract.
- Risks/study notes: Backend lookup dependence on order is a maintenance trap. `R_NIOS2_ILLEGAL` is a sentinel-like final reloc, so code should not assume dense valid ranges.
