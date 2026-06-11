# Research: sources/binutils-gdb/opcodes/cgen-asm.in

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-asm.in`
- Purpose: machine-generated template for target-specific CGEN assembler frontends, covering regex prefiltering, syntax-driven parsing, and final instruction selection/insertion.
- Important symbols: `@arch@_cgen_build_insn_regex` converts mnemonic/syntax descriptions into case-stable regexes; `parse_insn_normal` walks a `CGEN_SYNTAX` stream and delegates operands to `cd->parse_operand`; `@arch@_cgen_assemble_insn` hashes by mnemonic, regex-filters candidates, parses fields, inserts encoding bits, and returns the matched `CGEN_INSN`.
- Configuration model: target hooks are injected via macros/placeholders such as `@arch@`, `@prefix@`, `CGEN_PARSE_FN`, `CGEN_INSERT_FN`, `CGEN_ASM_LOOKUP_INSN`, and optional support/relaxation macros.
- Dependencies: requires target-generated descriptor/opcode headers plus generic CGEN services, POSIX regex (`xregex.h`), and libiberty.
- Integration role: this is the glue between target-generated opcode metadata and generic assembler plumbing; per-architecture generated files instantiate this template.
- Risks: regex filtering is only a lexical precheck and can reject/accept based on syntax approximation; error reporting varies with `CGEN_VERBOSE_ASSEMBLER_ERRORS`; parsing assumes mnemonic-first syntax and limited backtracking.
- Study notes: the syntax stream model is central: mnemonic marker, literal characters, and operand fields are all traversed uniformly; the regex builder explicitly avoids locale-sensitive case-insensitive regex matching.
