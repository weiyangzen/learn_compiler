# Research: sources/binutils-gdb/opcodes/msp430-dis.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/msp430-dis.c`
- Purpose: hand-written MSP430 disassembler that formats instructions textually, including classic MSP430 and MSP430X extension-word variants, comments, and some cycle-count annotations.
- Important symbols: low-level readers `msp430dis_read_two_bytes`, `msp430dis_opcode_unsigned`, `msp430dis_opcode_signed`; operand printers `print_as2_reg_name`, `print_as3_reg_name`; major decoders `msp430_nooperands`, `msp430_singleoperand`, `msp430_doubleoperand`, `msp430_branchinstr`, `msp430x_calla_instr`; `print_insn_msp430` is the entrypoint.
- Dependencies and integration: depends on `opcode/msp430.h` for `msp430_opcodes`, masks like `BYTE_OPERATION`, and MSP430 opcode metadata; uses `disassemble_info` and BFD helpers; unlike `msp430-decode.c`, this path builds strings directly rather than returning a structured decode object.
- Behavior details: recognizes extension words (`0x1800` mask), interrupt-vector region special-casing, emulated instructions, CALLA/PUSHM/POPM/MOVA/MSP430X forms, and repeat counts from extension words; prints comments for addressing interpretations (`PC rel.`, absolute, constant-generator cases) and warns on reserved/illegal combinations.
- Risks: logic is intricate and partly duplicated with the generated decoder, creating drift risk; there are many special cases keyed on exact opcodes or operand combinations; comments/cycle values are sometimes marked `FIXME`, so consumers should not treat timing annotations as authoritative.
- Study notes: this file is valuable for display policy and legacy compatibility, while `msp430-decode.c` is better for normalized semantics. Comparing both exposes where textual disassembly rules diverge from raw decode structure.
