# Research: sources/binutils-gdb/sim/rl78/main.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/main.c`
- Purpose: standalone RL78 simulator CLI.
- Important symbols/config: options `-t`, `-v`, `-d`, `-r`, `-M`, `-D`; `done()` prints clocks/count histogram; main loop either runs raw `decode_opcode` or trace/disassemble mode.
- Dependencies/integration: uses BFD loading, `rl78_load`, `sim_disasm_init`, and longjmp-based trap flow through `decode_jmp_buf`.
- Risks/study notes: MCU mode can be forced via `-M`; argv/program arguments after the binary name are not visibly passed into the simulated program; execution ends on RL78-specific step-result macros rather than generic sim engine services.
