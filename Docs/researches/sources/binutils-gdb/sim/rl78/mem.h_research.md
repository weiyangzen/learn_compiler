# Research: sources/binutils-gdb/sim/rl78/mem.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/mem.h`
- Purpose: RL78 memory API.
- Important symbols/config: `MEM_SIZE 0x100000`; raw `memory[]` exposure; read/write helpers for 8/16/24/32-bit values and blocks; mirror/RAM/ROM sizing APIs.
- Dependencies/integration: consumed throughout RL78 simulator.
- Risks/study notes: exposing raw `memory[]` couples higher layers to implementation details.
