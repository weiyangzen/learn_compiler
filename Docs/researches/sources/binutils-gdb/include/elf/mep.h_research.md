# Research: sources/binutils-gdb/include/elf/mep.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/mep.h`
- Purpose: MeP ELF ABI definitions with relocations, section flag `SHF_MEP_VLIW`, and dense `e_flags` bitfields for CPU, coprocessor, library status, and configuration index.
- Integration role: Comments explicitly state they are parsed by `bfd/mep-relocs.pl` to build parts of `bfd/elf32-mep.c`, so comment format is part of the build contract, not just documentation.
- Risks/study notes: Editing relocation comments can break code generation tooling. `EF_MEP_ALL_FLAGS` suggests backends validate the full bitmask, so adding bits is ABI-sensitive.
