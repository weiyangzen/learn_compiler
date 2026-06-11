# Research: sources/binutils-gdb/include/elf/tic6x.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/tic6x.h`
- Purpose: TI C6X ELF ABI header with relocations, processor-specific section/program/dynamic types, DSBT-related tags, build-attribute enums, ISA values, and unwind section names.
- Important config: `EF_C6000_REL`, `SHT_C6000_*`, `DT_C6000_DSBT_*`, `PT_C6000_PHATTR`, `PHA_*`, and the attribute enum built from `tic6x-attrs.h` define both binary format and runtime-linker contracts.
- Risks/study notes: Relocation numbers `253-255` are reserved for special linker/compiler markers (`ALIGN`, `FPHEAD`, `NOCMP`). The header mixes ABI-standard and explicitly undocumented tags, so backends must preserve them even if semantics are incomplete.
