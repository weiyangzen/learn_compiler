# Research: sources/binutils-gdb/opcodes/msp430-decode.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/msp430-decode.c`
- Purpose: generated MSP430/MSP430X decoder that converts an instruction stream into a structured `MSP430_Opcode_Decoded` object with operand kinds, sizes, flags, repeat metadata, and syntax template.
- Important symbols: `LocalData` carries decode state and byte-fetch callback; `getbyte_swapped` performs word-wise byte swapping because the chip is little-endian but the decoder logic is written in 16-bit big-endian terms; helper routines `immediate`, `encode_ad`, `encode_as`, `encode_rep_zc`, `dopc_to_id`, `sopc_to_id` build structured operands and opcode IDs; `msp430_decode_opcode` is the public entrypoint.
- Configuration and encoding model: macros like `DR`, `SM`, `SA`, `AS`, `ADX`, `BW`, `ABW`, `F_VNZC` compact operand/flag construction; extension-word handling is explicit via the `post_extension_word` label and `al_bit`, `srxt_bits`, `dsxt_bits`, enabling MSP430X 20-bit addressing and repeat/zero-carry controls.
- Dependencies and integration: uses `opcode/msp430-decode.h` for `MSP430_Opcode_Decoded` and operand/id enums, `bfd.h`, `opintl.h`, and `opcodes_error_handler`; the giant switch body is generated from `msp430-decode.opc` and should not be hand-edited.
- Risks: this is generator output with heavy label/goto reuse, so manual debugging is harder; correctness depends on subtle PC-relative formulas using `ld->pc`, `ld->op_ptr`, and extension bits; unsupported extension patterns fall back to `UNSUPPORTED()` instead of richer diagnostics.
- Study notes: the file is best read in layers: helper macros/functions first, then operand addressing rules, then the generated semantic cases. The extension-word case around `0x18` is the key MSP430X pivot.
