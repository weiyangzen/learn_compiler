# Research: sources/binutils-gdb/sim/pru/sim-main.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/pru/sim-main.h`
- Purpose: minimal PRU simulator bridge header to shared sim base types.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: provides the common type surface needed by PRU sources without adding PRU-local declarations.
- Risks/study notes: intentionally thin; real architecture state is in `pru.h`.
