# Research: sources/bpf-next/arch/x86/math-emu/fpu_entry.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_entry.c`
- Purpose: Main software-emulation entry point plus soft-fpu register save/restore helpers.
- Important symbols: `math_emulate()`, `valid_prefix()`, `math_abort()`, opcode tables `st_instr_table`/`type_table`, `fpregs_soft_set()`, `fpregs_soft_get()`.
- Dependencies/integration: Bridges trap-time register state, user-memory instruction fetch, address decoding, operand load/store, arithmetic dispatch, signal delivery, and regset interfaces.
- Risks/study notes: This is the integration hub. It explicitly handles segmented/VM86/protected-mode address forms, deferred exception delivery, instruction lookahead, and user-memory faults; any behavior study of the emulator should start here.
