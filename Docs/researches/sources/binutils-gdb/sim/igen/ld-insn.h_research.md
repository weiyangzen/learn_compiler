# Research: sources/binutils-gdb/sim/igen/ld-insn.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-insn.h`
- Purpose: defines the instruction-table DSL schema, parsed AST/data structures, and traversal/debug APIs.
- Important symbols: record-field enums, `function_entry`, `cache_entry`, model structs, `insn_field_cond`, `insn_field_entry`, `insn_bit_entry`, `insn_word_entry`, `insn_model_entry`, `insn_mnemonic_entry`, `insn_entry`, `insn_table`, and traversal/printing declarations.
- Dependencies/config: uses `insn_uint` as `uint64_t`, `max_insn_bit_size`, `filter`, `line_ref`, and `table_entry`.
- Integration role: foundational parser-layer contract used by loaders and all generators.
- Risks/study notes: many downstream algorithms depend on subtle invariants here, especially `bit[]` population, linked field ordering, `processors`/`model[]` population, and the distinction between pseudo-instructions (`nr_words == 0`) and real instructions.
