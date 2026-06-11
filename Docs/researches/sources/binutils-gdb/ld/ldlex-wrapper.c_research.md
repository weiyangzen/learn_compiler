# Research: sources/binutils-gdb/ld/ldlex-wrapper.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldlex-wrapper.c`
- Purpose: tiny build wrapper that forces `sysdep.h` to be included before generated `ldlex.c`.
- Important symbols/configuration: no local API; simply `#include "sysdep.h"` then `#include "ldlex.c"`.
- Dependencies: relies on flex output in `ldlex.c` including `stdio.h` too early; `sysdep.h` must run first so `config.h`-controlled ABI macros like `_FILE_OFFSET_BITS` take effect.
- Integration role: build-system glue for the lexer compilation unit.
- Risks/study notes: this file exists purely to stabilize compilation environment; if lexer generation changes, this ordering dependency is easy to miss.
