# Research: sources/elfutils/libelf/libelfP.h

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/libelfP.h`
Massive internal header defining libelf private types, state layout, macros, error codes, locking helpers, and internal entry points. Key pieces are class-generic name macros (`ElfW2`, `ELFW2`), fixed external-size constants, `Elf_Data_Scn`, `Elf_Scn`, `Elf`, the internal error enum, translation tables, `INVALID_NDX`, note-alignment helpers, and a large set of `__elf*`/`__gelf*` internal function declarations. This file is the integration nexus of the whole library; study it to understand descriptor lifetime, lock ownership, dirty flags, and why so many GElf functions cast public `Elf_Data*` to private structures.
