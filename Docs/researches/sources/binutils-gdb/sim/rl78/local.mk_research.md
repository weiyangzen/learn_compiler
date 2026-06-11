# Research: sources/binutils-gdb/sim/rl78/local.mk

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/local.mk`
- Purpose: RL78 simulator build recipe.
- Important symbols/config: library consists of `load.o`, `mem.o`, `cpu.o`, `rl78.o`, `gdb-if.o`, `trace.o`; standalone runner links `main.o`.
- Dependencies/integration: standard sim build glue with `modules.c` override and `hw-config.h` dependency.
- Risks/study notes: no shared `sim-resume.o` because resume logic is custom in `gdb-if.c`.
