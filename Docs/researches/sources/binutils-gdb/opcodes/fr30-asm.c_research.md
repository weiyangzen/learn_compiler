# Research: sources/binutils-gdb/opcodes/fr30-asm.c

Source group: `group-000543-6e147c4b7c47`
Grouped report: `Docs/researches/groups/group-000543-6e147c4b7c47_research.md`

## `sources/binutils-gdb/opcodes/fr30-asm.c`
- Purpose: machine-generated FR30 assembler front end. It parses operand text, filters candidate instructions with regexes, and invokes the generic CGEN inserter to encode bytes.
- Important symbols: `parse_register_number` and `parse_register_list` implement the special `(rX,...)` syntax for `ldm/stm`; `fr30_cgen_parse_operand` is the operand switchboard using CGEN keyword/integer/address parsers plus custom register-list handlers; `fr30_cgen_build_insn_regex` converts syntax templates into case-tolerant regexes; `parse_insn_normal` performs syntax-directed parsing; `fr30_cgen_assemble_insn` is the main assembly entry point.
- Dependencies: FR30 descriptor/opcode tables, CGEN parser helpers such as `cgen_parse_keyword`, `cgen_parse_unsigned_integer`, `cgen_parse_signed_integer`, `cgen_parse_address`, regex support from `xregex.h`, and `CGEN_INSERT_FN` provided by the instruction builder side.
- Integration role: this is the text-to-fields bridge between mnemonic lookup and bitfield insertion. It relies on hashed instruction lists already prepared in the CPU descriptor and on opcode regexes built during init.
- Risks: register-list parsing is strict and manual, with a few edge-case assumptions around commas and closing `)`; comments note the parser is effectively all-or-nothing and lacks backtracking; `parse_insn_normal` assumes mnemonic-first syntax and benefits from GAS whitespace scrubbing; `fr30_cgen_assemble_insn` passes `pc = 0` into insertion, so any true PC-relative fixup behavior must come from queued relocations or other layers, not from this call site alone.
- Study notes: the regex step is only a cheap lexical prefilter. Real acceptance happens in `parse_insn_normal` and then in the insert phase. For FR30 operand behavior, this file is the best place to see which operands are plain CGEN numerics and which require custom parsing.
