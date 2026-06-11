# Research: sources/binutils-gdb/opcodes/lm32-opc.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-opc.c`
- Purpose: generated LM32 opcode/syntax database. It defines instruction formats, opcode base values, syntax strings, alias entries, and assembler/disassembler hash initialization.
- Important symbols/config: `CGEN_IFMT` instances like `ifmt_add`, `ifmt_addi`, `ifmt_bi` define masks and field layouts; `lm32_cgen_insn_opcode_table` maps each instruction to syntax plus base encoding; alias instructions such as `ret`, `mv`, `mva`, `lwgprel`, `lwgotoff` are present as normal instruction entries flagged elsewhere; `lm32_cgen_init_opcode_table` compiles per-insn regexes and installs hash callbacks.
- Dependencies: consumes ifield definitions from `lm32-desc.h`, regex builder from `lm32-asm.c`, and `CGEN_INSN` storage allocated by `lm32-desc.c`. Hash behavior is partially overridden by `lm32-opc.h`.
- Integration role: canonical source for syntax and opcode matching used by both assembler and disassembler. The assembler hashes mnemonics and regex-matches syntax; the disassembler hashes top opcode bits and checks masks/base values.
- Risks/study notes: macro-insn tables are empty here, so aliasing is represented as ordinary table entries rather than expansion programs. Many aliases reuse the same binary formats as base instructions; distinguishing canonical vs alias output depends on instruction attributes and disassembly lookup policy, not on separate encodings.
