# Research: sources/binutils-gdb/opcodes/lm32-ibld.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-ibld.c`
- Purpose: CGEN-generated LM32 instruction builder/extractor. It owns the bitfield-level encode/decode path between `CGEN_FIELDS` and raw instruction words.
- Important symbols/config: `insert_normal` and `extract_normal` are generic bitfield helpers with signed/range handling. `lm32_cgen_insert_operand` and `lm32_cgen_extract_operand` map LM32 operand enums to concrete bit positions and transformations. `lm32_cgen_init_ibld_table` wires function tables into `CGEN_CPU_DESC`.
- Dependencies: uses field metadata from `lm32-desc.h`, syntax scanning from CGEN macros, and target byte-order helpers such as `cgen_get_insn_value`/`cgen_put_insn_value`. PC-relative math uses `pc` and arithmetic shifts for branch/call immediates.
- Integration role: shared backend for assembler insertion and disassembler extraction. `lm32-asm.c` parses textual operands into `fields`; this file materializes them into instruction bits. `lm32-dis.c` goes the other direction.
- Risks/study notes: LM32 is configured with `CGEN_INT_INSN_P`, so many paths operate on integral instruction values rather than byte arrays. Branch/call encoding shifts by 2 and stores signed offsets; extraction reconstructs absolute targets from encoded displacement plus `pc`. Range checking is centralized in `insert_normal`, making it the first place to inspect operand overflow errors.
