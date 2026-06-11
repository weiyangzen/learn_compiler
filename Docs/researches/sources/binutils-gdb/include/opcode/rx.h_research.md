# Research: sources/binutils-gdb/include/opcode/rx.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/rx.h`
- Purpose: RX instruction decode interface for libopcodes, again intended for simulator/GDB/disassembler sharing. `rx_decode_opcode(...)` returns a normalized `RX_Opcode_Decoded`.
- Important symbols: `RX_Size`, `RX_Operand_Type`, and a large `RX_Opcode_ID` enum covering integer, branch, string, FP, bit, system, and double-precision forms; condition-code macros `RXC_*`; operand/result structures with up to three operands and explicit flag-update masks `flags_0/flags_1/flags_s`.
- Dependencies/integration/risks: consumers rely on the documented `%`-style `syntax` mini-format and the register-number convention `0..15` GPR, `16..31` control, `32..47` condition codes. Risks are the very broad semantic enum surface, duplicate/no-op opcode variants (`nop2`..`nop7`), and again `char *syntax` plus implicit format-string interpretation.
