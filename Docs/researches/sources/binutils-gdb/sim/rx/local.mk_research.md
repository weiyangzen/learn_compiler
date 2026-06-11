# Research: sources/binutils-gdb/sim/rx/local.mk

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/local.mk`
- Purpose: RX simulator build recipe.
- Important symbols/config: `AM_CPPFLAGS_%C% = $(SIM_RX_CYCLE_ACCURATE_FLAGS)`; library includes FPU, loader, memory, misc, registers, core RX semantics, syscalls, trace, GDB adapter, and error engine; installs `%D%/README.txt` as docs.
- Dependencies/integration: configure-substituted cycle-accurate flag changes compiled behavior and struct layout.
- Risks/study notes: standalone runner uses `main.o`, distinct from the GDB adapter path.
