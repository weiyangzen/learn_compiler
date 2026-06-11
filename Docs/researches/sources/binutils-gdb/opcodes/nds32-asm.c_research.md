# Research: sources/binutils-gdb/opcodes/nds32-asm.c

Source group: `group-000570-ead9a862526c`
Grouped report: `Docs/researches/groups/group-000570-ead9a862526c_research.md`

## `sources/binutils-gdb/opcodes/nds32-asm.c`
- Purpose: core NDS32 assembler backend. It turns mnemonic text plus operands into an `nds32_asm_insn_t` by looking up opcode forms, parsing operands, validating ranges, and writing encoded bits into `pinsn->insn`.
- Important symbols: `nds32_operand_fields[]` is the operand schema table; each entry defines bit position/width, shift, hardware-resource class, and optional custom parser. `nds32_opcodes[]` is the large declarative instruction table: mnemonic, syntax template, base encoding, size, ISA/extension attributes, implicit def/use, and linked-list chaining for overloads.
- Syntax/config model: instruction strings use a mini grammar: `%` input, `=` output, `&` both, `{...}` optional operands. `build_opcode_syntax()` compiles these strings into `lex_t` sequences once, and `parse_insn()` retries all optional-operand combinations via `opc->variant`.
- Dependencies/integration: relies on `opcode/nds32.h` for encoding macros like `OP6`, `ALU1`, `AUDIO`; on `nds32-asm.h` for public types/constants; on libiberty/hashtab for lookup tables; and on caller-supplied `pdesc->parse_operand` for numeric/symbol parsing and relocation-bearing operands.
- Parsing behavior: `parse_operand()` handles keyword resources (`HW_GPR`, `HW_SR`, etc.), immediates (`HW_INT`, `HW_UINT`), relocation modifiers `hi20(...)`, `lo12(...)`, `lo20(...)`, def/use tracking, reduced-register checks, and final bit insertion. Custom parsers cover special packed formats such as `re`, `re2`, `fe5`, `pi5`, and many audio-extension operands.
- Risks: assembler state is not reentrant. File-static globals like `aext_a30b20`, `aext_rte`, `aext_im5_ip`, and `aext_im6_ip` carry operand-correlation state across parse callbacks, so concurrent assembly would race. Hash tables are initialized globally with no visible teardown/reset path. Much correctness depends on string-table consistency between operand names and templates.
- Study notes: this file is mostly table-driven ISA specification plus a small parsing engine. For understanding behavior, follow `nds32_asm_init()` -> hash-table builders -> `nds32_assemble()` -> `parse_insn()` -> `parse_operand()`.
