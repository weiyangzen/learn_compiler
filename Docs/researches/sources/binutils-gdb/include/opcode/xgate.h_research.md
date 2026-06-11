# Research: sources/binutils-gdb/include/opcode/xgate.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/opcode/xgate.h`
- Purpose: public opcode-table interface for the Freescale XGATE target.
- Important symbols: CCR bit masks (`XGATE_*_BIT`), cycle/access notation masks (`XGATE_CYCLE_*`), operand-format strings (`XGATE_OP_*`), CPU variant bits (`XGATE_V1`..`V3`), and `struct xgate_opcode`.
- Data contract: each opcode record carries mnemonic, operand constraint string, bit-format string, encoded opcode, cycle bounds, flag effects, and architecture applicability.
- Integration role: GAS uses operand format strings to parse operands; opcode table itself is declared external (`xgate_opcodes[]`, `xgate_num_opcodes`) and likely defined in a `.c`.
- Risks/study notes: operand strings are dense and domain-specific; macro-generated pseudo-formats like `XGATE_OP_IMM16mADD` imply multi-instruction expansion, not a single ISA opcode; table order is explicitly unstable, so lookup code must not depend on declaration order.
