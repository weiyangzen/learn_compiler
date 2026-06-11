# Research: sources/binutils-gdb/gdb/bsd-uthread.h

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/bsd-uthread.h`
- Purpose: Public API for architecture code to register BSD user-thread context supply/collect callbacks.
- Important symbols/configuration:
  - `bsd_uthread_set_supply_uthread`
  - `bsd_uthread_set_collect_uthread`
- Dependencies:
  - Uses `gdbarch`, `regcache`, `CORE_ADDR`.
- Integration role:
  - Decouples generic thread-library discovery from arch-specific register layout handling.
- Risks:
  - Missing `collect_uthread` would make register writes for inactive threads unsupported or incorrect.
- Study notes:
  - This header pairs directly with the per-`gdbarch` registry in `bsd-uthread.c`.
