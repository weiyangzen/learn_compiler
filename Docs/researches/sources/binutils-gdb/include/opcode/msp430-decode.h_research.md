# Research: sources/binutils-gdb/include/opcode/msp430-decode.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/msp430-decode.h`
- Defines the structured decode result for MSP430 instructions and the API `msp430_decode_opcode`.
- Important symbols: `MSP430_Opcode_ID`, `MSP430_Operand_Type`, `MSP430_Register`, `MSP430_Condition`, `MSP430_Opcode_Operand`, `MSP430_Opcode_Decoded`, and flag constants `MSP430_FLAG_C/Z/N/V`.
- Integration role: unlike plain opcode tables, this header exposes a semantic decoder result with status-flag behavior, repeat semantics, operand addressing modes, 430x compatibility mode handling, and decoded syntax text.
- Dependencies: C/C++ linkage wrapper only; the decoder callback `int (*)(void *)` suggests external memory-fetch or extension-word acquisition during decode.
- Risks: `syntax` is a mutable `char *`, not `const char *`; bitfields in `MSP430_Opcode_Operand` and `MSP430_Opcode_Decoded` depend on compiler layout; semantics like `repeat_reg`, `ofs_430x`, and `zc` are subtle and easy to mishandle in simulators or analysis tools.
- Study notes: this file is the semantic counterpart to `msp430.h`. Read this for decoded meaning, and `msp430.h` for static opcode-table definitions.
