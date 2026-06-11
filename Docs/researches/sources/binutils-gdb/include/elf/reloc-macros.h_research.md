# Research: sources/binutils-gdb/include/elf/reloc-macros.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/reloc-macros.h`
- Purpose: Core metaprogramming header used by almost every target header here. It can either generate relocation enums or, when `RELOC_MACROS_GEN_FUNC` is defined, generate relocation-number-to-string functions used by tools like `readelf`.
- Important mechanics: `RELOC_NUMBER`, `FAKE_RELOC`, `EMPTY_RELOC`, and `END_RELOC_NUMBERS` change meaning by mode. In enum mode, fake/empty entries still affect symbol values; in function mode, `FAKE_RELOC` and `EMPTY_RELOC` are suppressed from the switch.
- Risks/study notes: The comment about `END_RELOC_NUMBERS` sentinel values is crucial; a synonym/fake reloc placed last can silently make the end symbol misleading. This header explains why many target files carry “internal only” or “fake” reloc names.
