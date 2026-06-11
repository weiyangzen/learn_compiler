# Research: sources/binutils-gdb/sim/igen/ld-insn.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-insn.c`
- Purpose: parses the instruction-table DSL into `insn_table`, including instruction formats, conditionals, models, helper functions, cache rules, mnemonics, includes, and options.
- Important symbols: `load_insn_table`, `parse_insn_word`, `parse_insn_words`, `parse_option_record`, `parse_function_record`, `parse_insn_model_record`, `parse_insn_mnemonic_record`, `print_insn_words`, plus traversal and extensive dump helpers.
- Dependencies/config: heavily uses `table_*`, `filter_*`, and global `options` for width/bit-number interpretation, filtering, warning policy, and multi-sim behavior. It also attaches cache entries and model metadata that later generators consume.
- Integration role: this is the primary front-end parser for the `.igen` instruction description language; everything downstream relies on the exact structures it builds.
- Risks/study notes: parsing is permissive but stateful. Conditional field references are resolved after all words are parsed, and mismatched widths or forward references are rejected. Old and new record formats coexist, which increases ambiguity and maintenance cost.
