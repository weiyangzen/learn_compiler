# Research: sources/binutils-gdb/include/opcode/tic54x.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/tic54x.h`
- Purpose: opcode-template interface for TMS320C54x, focused on operand typing, parallel forms, condition/status symbol tables, and a disassembler lookup API.
- Important symbols: `tic54x_symbol`; `enum optype` with many operand encodings and optionality via `OPT`; `insn_template` with opcode/mask, flags, optional second-word opcode fields, and separate parallel-instruction operand descriptions. Externs expose the main opcode tables, symbol tables, and `tic54x_get_insn(...)`.
- Dependencies/integration/risks: consumers depend on many bit-decoding macros embedded inside `insn_template` definitions (`SHIFT`, `XMEM`, `MMRX`, etc.), plus branch/control flags such as `FL_DELAY`, `FL_PAR`, `FL_EXT`. The design is compact but dense; optional operands and dual opcode words make manual reasoning about matching precedence harder.
