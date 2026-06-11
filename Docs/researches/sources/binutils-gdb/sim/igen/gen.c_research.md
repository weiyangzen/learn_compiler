# Research: sources/binutils-gdb/sim/igen/gen.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen.c`
- Purpose: constructs and expands the internal decode tree (`gen_table` / `gen_entry`) from parsed instructions and decode rules, then derives the unique semantic-function list.
- Important symbols: comparison helpers (`insn_field_cmp`, `insn_word_cmp`, `opcode_bits_cmp`), tree builders (`make_gen_tables`, `gen_entry_expand_insns`, `gen_entry_find_opcode_field`, `gen_entry_expand_opcode`), traversal (`gen_entry_traverse_tree`, `gen_entry_depth`), and semantic collection (`gen_tables_expand_semantics`).
- Dependencies/config: depends on parsed `insn_table`, `decode_table`, global `options.decode.*`, `options.trace.*`, `options.gen.multi_sim`, and model/filter data. It uses decode-rule metadata like `with_duplicates`, `with_combine`, `gen`, `paths`, and conditional masks.
- Integration role: this is the central normalization pass between loaders (`ld-*.c`) and emitters (`gen-*.c`). All generated code quality depends on the correctness of this tree expansion.
- Risks/study notes: duplicate detection/merging rules are subtle and order-sensitive. Conditional field expansion can fail if a referenced field has not already been forced into an opcode path. Illegal instruction padding for array/goto/padded-switch generation is injected here, not in the emitters.
