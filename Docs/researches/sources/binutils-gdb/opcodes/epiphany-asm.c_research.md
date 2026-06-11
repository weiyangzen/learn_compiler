# Research: sources/binutils-gdb/opcodes/epiphany-asm.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/epiphany-asm.c`
- Purpose: CGEN-generated Epiphany assembler frontend: operand parsers, regex builder for syntax filtering, generic syntax-driven instruction parsing, and instruction assembly selection.
- Important symbols: Custom parsers `parse_shortregs`, `parse_simm_not_reg`, `parse_uimm_not_reg`, `parse_postindex`, `parse_imm8`, `parse_imm16`, `parse_branch_addr`; dispatch hook `epiphany_cgen_parse_operand`; setup hook `epiphany_cgen_init_asm`; regex builder `epiphany_cgen_build_insn_regex`; syntax parser `parse_insn_normal`; main assembler selector `epiphany_cgen_assemble_insn`.
- Dependencies: Heavy CGEN dependency surface: `epiphany-desc.h`, `epiphany-opc.h`, keyword tables, CGEN parse/insert hooks, regex APIs, BFD relocation codes, and libiberty helpers.
- Integration role: Converts textual Epiphany assembly into parsed `CGEN_FIELDS` and encoded instruction bytes, deferring actual field insertion to generated CGEN insert functions.
- Risks: Parsing rules deliberately reject register-looking operands in some immediate contexts to avoid ambiguous forms like immediate-vs-register `mov`. Relocation support is operand-specific and easy to get wrong if syntax or operand definitions drift.
- Study notes: `%high(...)` and `%low(...)` are special-cased in `parse_imm16`. Branch-address parsing insists on PC-relative reloc semantics, even converting numeric literals into a `.+offset` form to reuse address parsing.
