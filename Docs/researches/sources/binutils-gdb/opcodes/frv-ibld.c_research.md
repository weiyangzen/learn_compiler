# Research: sources/binutils-gdb/opcodes/frv-ibld.c

Source group: `group-000545-e5c7f4ebb481`
Grouped report: `Docs/researches/groups/group-000545-e5c7f4ebb481_research.md`

## `sources/binutils-gdb/opcodes/frv-ibld.c`
- Purpose: machine-generated instruction builder/extractor for FR-V. It inserts operand values into encoded instructions, extracts operand values from encoded instructions, and exposes generic getters/setters over `CGEN_FIELDS`.
- Important symbols/configuration: low-level helpers `insert_normal` and `extract_normal`; whole-instruction handlers `insert_insn_normal` and `extract_insn_normal`; operand switch tables `frv_cgen_insert_operand` and `frv_cgen_extract_operand`; field accessors `frv_cgen_get_*_operand` / `frv_cgen_set_*_operand`; initializer `frv_cgen_init_ibld_table`.
- Encoding/decoding details: bit placement is driven by `(word_offset, start, length, word_length, total_length)` tuples and the architecture-wide `CGEN_INSN_LSB0_P 1` convention from `frv-desc.h`. PC-relative operands are normalized during insert/extract, e.g. `LABEL16` stores `(target - pc) >> 2`, while `LABEL24` is split into high/low pieces (`f_labelH6`, `f_labelL18`). Composite operands like `SPR` and `U12` are similarly split/joined across multiple subfields.
- Dependencies: uses CGEN core types/macros, `dis-asm.h`/BFD for memory fetch context during extraction, `frv-desc.h` operand IDs and field names, and `frv-opc.h` for instruction metadata. `safe-ctype.h` is included but not visibly used in this excerpt.
- Integration role: this file supplies the `cd->insert_operand`, `cd->extract_operand`, and operand accessor callbacks that both assembler-side encoding and disassembler-side field extraction rely on. `frv-dis.c` explicitly initializes and uses these tables.
- Risks/study notes: `insert_normal` uses a static `errbuf`, so error reporting is not reentrant/thread-safe. The file is mostly duplicated switch logic across insert/extract/get/set paths; correctness depends on generator consistency, because manual auditing is expensive. Because this is generated code, any visible quirk such as adjusted condition-register numbering (`CRJ_INT` adds/subtracts 4) or signed high-half handling for split operands should be studied at the CGEN description level, not patched here.
