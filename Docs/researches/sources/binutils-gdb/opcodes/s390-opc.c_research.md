# Research: sources/binutils-gdb/opcodes/s390-opc.c

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/s390-opc.c`
- Purpose: central S/390 opcode metadata module. It defines operand descriptors, instruction-format macros, `.insn` format blueprints, and then includes the generated opcode table.
- Important symbols: `s390_operands[]`; the operand index macros (`R_*`, `F_*`, `V_*`, `D_*`, `I*`, `U*`, `J*`); `OP8`/`OP16`/`OP32`/`OP48`; large `INSTR_*` and `MASK_*` macro families; `s390_opformats[]`; `s390_num_opformats`; `#include "s390-opc.tab"`.
- Dependencies: `opcode/s390.h` and the generated `s390-opc.tab`.
- Integration role: this file is the data backbone for both disassembly and assembly. `s390-dis.c` uses `s390_operands[]` and `s390_opcodes[]`; assemblers can use `s390_opformats[]` for `.insn`-style encoding.
- Risks: correctness is macro- and data-heavy rather than algorithmic, so mistakes are hard to spot in review; the generated include is a hard dependency; many format/mask pairs are visually similar, making drift easy when the ISA evolves.
- Study notes: `s390_operands[]` encodes field width, bit offset, and semantic flags only. All extraction/printing policy lives elsewhere, which keeps this file purely declarative.
