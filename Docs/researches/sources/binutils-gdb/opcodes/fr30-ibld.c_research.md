# Research: sources/binutils-gdb/opcodes/fr30-ibld.c

Source group: `group-000544-6fa8ac7e5112`
Grouped report: `Docs/researches/groups/group-000544-6fa8ac7e5112_research.md`

## `sources/binutils-gdb/opcodes/fr30-ibld.c`
- Purpose: generated instruction build/extract support for FR30. It provides generic bitfield insertion/extraction plus FR30-specific operand transforms for assembler and disassembler use.
- Important symbols/config: `insert_normal`, `extract_normal`, `insert_insn_normal`, `extract_insn_normal`, `fr30_cgen_insert_operand`, `fr30_cgen_extract_operand`, and the getter/setter families for `CGEN_FIELDS`.
- Key behavior: `insert_normal` performs range checking based on `CGEN_IFLD_*` attributes before patching bits into target-order instruction storage. `extract_normal` reads/scales/sign-extends field values out of `insn_value` or lazily fetched bytes. Operand cases handle FR30-specific transforms such as split `I20` encoding, PC-relative branch labels (`LABEL9/12`), and scaled displacements/immediates (`DIR10`, `DISP10`, `U10`, `UDISP6`, `S10`).
- Dependencies: includes `fr30-desc.h`, `fr30-opc.h`, `cgen/basic-modes.h`, `dis-asm.h`, BFD, and CGEN helper APIs such as `cgen_get_insn_value`, `cgen_put_insn_value`, and `cgen_signed_overflow_ok_p`.
- Integration role: assembler insertion, disassembler extraction, and late operand fixup all converge here. `fr30_cgen_init_ibld_table` wires these handlers into `CGEN_CPU_DESC`, making this file the execution core behind both text assembly and binary decode.
- Risks: many parallel switch statements must stay perfectly aligned across insert/extract/get/set paths; generator drift or manual edits would create subtle operand corruption. Range errors use a static `errbuf`, so diagnostics are not thread-safe. Several transforms depend on arithmetic shifts and fixed-width assumptions, which are correct for the generated target model but brittle if ported casually.
- Study notes: this file is the best source for exact FR30 operand encoding rules. When studying branch or displacement semantics, the insert/extract cases are more authoritative than mnemonic syntax because they show scaling and PC-bias explicitly.
