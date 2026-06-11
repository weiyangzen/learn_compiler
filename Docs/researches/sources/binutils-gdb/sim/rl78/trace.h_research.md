# Research: sources/binutils-gdb/sim/rl78/trace.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/trace.h`
- Purpose: RL78 tracing/disassembly API declarations.
- Important symbols/config: `sim_disasm_init`, `sim_disasm_one`, `sim_get_current_source_location`.
- Dependencies/integration: included by RL78 GDB and standalone frontends.
- Risks/study notes: thin header; implementation side owns all global caches.
