# Research: sources/binutils-gdb/opcodes/iq2000-asm.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/iq2000-asm.c`
- Generated assembler front-end for IQ2000/IQ10. It parses textual instructions into `CGEN_FIELDS`, validates operand forms, inserts bits, and returns the matched `CGEN_INSN`.
- Important symbols: `iq2000_cgen_insn_supported`, operand helpers `parse_mimm`, `parse_imm`, `parse_jtargq10`, `parse_hi16`, `parse_lo16`, `parse_mlo16`, operand dispatcher `iq2000_cgen_parse_operand`, regex builder `iq2000_cgen_build_insn_regex`, parser `parse_insn_normal`, and entry point `iq2000_cgen_assemble_insn`.
- Key parsing behavior: it explicitly rejects register-looking tokens where immediates are expected, supports `%hi(...)`, `%uhi(...)`, `%lo(...)`, and negated `%lo(...)`, and threads BFD relocation kinds like `BFD_RELOC_HI16`, `BFD_RELOC_LO16`, and `BFD_RELOC_IQ2000_OFFSET_21` through `cgen_parse_address`.
- Integration role: this file sits between raw assembly text and the bit-builder in `iq2000-ibld.c`/opcode tables. It uses CGEN hash lists plus regex prefiltering to narrow candidate instructions before full parse/insert.
- Risks/study notes: parsing assumes mnemonic-first syntax and leans on GAS-like whitespace normalization; regex matching is case-insensitive only in an explicit C-locale-safe way, not via locale-sensitive regex flags; verbose error reporting prefers insert-time range errors, which is useful when two syntactically similar candidates compete.
