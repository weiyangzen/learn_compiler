# Research: sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui.S`
Purpose: validates that a hard-coded list of 16-bit undefined/illegal encodings trap in supervisor mode and are counted by the exception handler. `BEGIN` emits 20 raw `.dw` opcodes, then `XHANDLE` masks `SEQSTAT` to EXCAUSE, accepts both `0x21` undefined-instruction and `0x22` illegal-combination, advances `RETX` by 2, and increments `R5`; `CHECKREG(r5, 20)` is the observable assertion. It depends on the standard interrupt bootstrap macros and a supervisor-mode path via `EVT15`; study note is that this file mixes true undefined opcodes (`0x41FD..0x41FF`) with special illegal-combination cases (`0x9040...0x9180`), which explains the dual accepted causes.
