# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t04_sub.s

Source group: `group-000380-3976d1b0c5ce`
Grouped report: `Docs/researches/groups/group-000380-3976d1b0c5ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t04_sub.s`
- Purpose: companion regression corpus to `t03_add.s`, covering the H8/300SX `sub` instruction family with essentially the same operand-shape matrix. It validates subtraction decoding across all major widths and addressing modes.
- Important symbols/configuration: identical minimal assembly harness: `.h8300sx`, `_start`, no runtime scaffolding, and a final `.note.GNU-stack` section. The file is intended as machine-readable test data rather than human-oriented example code.
- Important instruction coverage: `sub.b`, `sub.w`, `sub.l`; immediate short and wide forms; register-register arithmetic; register/memory and memory/memory forms; indexed and absolute operands; pre/post increment and decrement addressing; 16-bit signed-looking displacements and 32-bit full addresses.
- Dependencies/integration role: plugs into the same GDB disassembly test flow as the add and mov files, providing a subtraction-specific oracle. Because `sub` often shares encoding structure with `add` but differs in opcode fields, this file helps catch table aliasing or mnemonic-selection bugs.
- Risks: strongest risk is silent divergence from `t03_add.s` when one file is updated and the other is not; the huge amount of duplicated structure increases maintenance cost; since only encodings are exercised, semantic corner cases like flags or execution effects are outside scope.
- Study notes: best read side-by-side with `t03_add.s`. The operand matrix is nearly identical, so the main study value is seeing which opcode bytes change between add/sub while the addressing-mode scaffolding stays constant.
