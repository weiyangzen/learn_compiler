# Research: sources/binutils-gdb/opcodes/cgen-ibld.in

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-ibld.in`
- Purpose: machine-generated template for target-specific instruction insertion/extraction, shared by CGEN assemblers and disassemblers.
- Important symbols: `insert_normal` validates/sign-extends and writes operand fields; `insert_insn_normal` seeds the base opcode then walks syntax operands calling `cd->insert_operand`; `extract_normal` reads a field from an instruction value or cached bytes and applies sign extension; `extract_insn_normal` walks syntax operands calling `cd->extract_operand`; helper paths differ for `CGEN_INT_INSN_P` vs byte-buffer encodings.
- Configuration model: parameterized by target headers/macros and by descriptor properties like `base_insn_bitsize`, `min_insn_bitsize`, `insn_endian`, and `CGEN_INSN_LSB0_P`.
- Dependencies: generic CGEN descriptor/opcode/bits helpers, `dis-asm.h`, BFD, and target-generated headers.
- Integration role: this is the core field pack/unpack engine underlying generated assemblers/disassemblers; target-specific operand handlers plug into these generic bit operations.
- Risks: several bit-mask expressions assume `length > 0` and word sizes that fit `unsigned long`; behavior for oversized word lengths aborts; range checks have nuanced signed/unsigned special cases, especially for hosts wider than 32 bits.
- Study notes: the template cleanly separates syntax traversal from bitfield mechanics; `CGEN_INT_INSN_P` is a major build-time fork that changes whether instructions are manipulated as host integers or target-endian byte arrays.
