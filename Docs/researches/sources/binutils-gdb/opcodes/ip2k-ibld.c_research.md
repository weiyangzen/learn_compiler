# Research: sources/binutils-gdb/opcodes/ip2k-ibld.c

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-ibld.c`
- Generated instruction builder/extractor for IP2K. This is the low-level bit-manipulation layer shared by assembler-side encoding and disassembler-side field extraction.
- Core symbols: generic helpers `insert_normal`, `extract_normal`, `insert_insn_normal`, `extract_insn_normal`, plus target dispatchers `ip2k_cgen_insert_operand`, `ip2k_cgen_extract_operand`, `ip2k_cgen_get_*_operand`, `ip2k_cgen_set_*_operand`, and `ip2k_cgen_init_ibld_table`.
- Configuration: because `CGEN_INT_INSN_P` is set, the primary path packs/extracts fields from integral instruction values rather than byte arrays. Bit placement follows the LSB0 numbering rules from the descriptor header.
- Integration role: assembler code uses this layer to validate ranges and insert fields into opcodes; disassembler code uses the same metadata to recover `CGEN_FIELDS` from raw instruction words. The init hook plugs these handlers into `CGEN_CPU_DESC`.
- Risks/study notes: several conceptual operands reuse the same physical field (`addr16h`, `addr16l`, and `lit8` all share `f_imm8`), so meaning comes from the instruction opcode plus printer; semantic-only operands (`pabits`, `zbit`, `cbit`, `dcbit`) are no-ops in insert/extract and always report zero through getter helpers.
