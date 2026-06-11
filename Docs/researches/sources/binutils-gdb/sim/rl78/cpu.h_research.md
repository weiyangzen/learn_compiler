# Research: sources/binutils-gdb/sim/rl78/cpu.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/cpu.h`
- Purpose: public RL78 simulator core declarations and step-result ABI.
- Important symbols/config: scalar typedefs; `pc`; register access APIs; condition API; step-result encoding macros (`RL78_MAKE_*`, `RL78_*` predicates); tracing/timer/cycle globals.
- Dependencies/integration: shared across RL78 standalone, GDB adapter, memory, loader, tracing, and execution files.
- Risks/study notes: single global machine model rather than per-instance objects; longjmp-based exception flow is exposed via `decode_jmp_buf`.
