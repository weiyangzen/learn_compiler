# Research: sources/binutils-gdb/sim/rl78/gdb-if.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/gdb-if.c`
- Purpose: GNU sim/GDB adapter for the RL78 “minisim”.
- Important symbols/config: singleton `sim_state`; `sim_open` parses `g10/g13/g14` modes; `sim_load` and `sim_create_inferior` call `rl78_load`; memory/register fetch/store bridge functions; `sim_resume` loop around `decode_opcode`; `sim_do_command` supports `trace` and `verbose`.
- Dependencies/integration: relies on global-state subsystems (`cpu`, `mem`, `load`, `trace`) rather than per-CPU structures; maps RL78/newlib stop codes to GDB signals.
- Risks/study notes: only one simulator instance is supported; register sizing is simplistic (`PC` 4 bytes, everything else 1 byte); `sim_open` warns if kind is not debug but does not reject it; memory map command completion is stubbed.
