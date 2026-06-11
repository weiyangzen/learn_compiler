# Research: sources/binutils-gdb/sim/rl78/trace.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/trace.c`
- Purpose: RL78 source/disassembly tracing subsystem.
- Important symbols/config: BFD/disassembler setup in `sim_get_current_source_location`; source file cache via `Files`; symbol filtering/sorting; `sim_disasm_one` prints source lines, symbol labels, opcode bytes, and disassembly.
- Dependencies/integration: uses BFD symbol/line APIs, target disassemblers (`print_insn_rl78*` variants), and current `pc`/memory accessors.
- Risks/study notes: file lookup strips leading path components until a host file is found, which is convenient but potentially ambiguous; uses global cached state and stdout formatting heavily.
