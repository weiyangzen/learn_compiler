# Research: sources/binutils-gdb/sim/ppc/ld-insn.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-insn.c`
- Purpose: loader/parser/expander for PPC instruction tables, including instruction formats, function entries, model metadata, include expansion, and opcode-tree construction.
- Important symbols: `parse_insn_format`, `load_insn_table`, `insn_table_insert_insn`, traversal helpers, `insn_table_find_opcode_field`, `insn_table_expand_insns`; global model lists (`models`, `model_macros`, etc.).
- Dependencies: `table`, `filter`, `filter-ppc`, `ld-decode`, `ld-cache`, `igen`; optional `MAIN` dump tooling.
- Integration role: core front-end for `igen`, transforming `.igen` tables into sorted instruction lists and recursive decode trees.
- Notable behavior: instruction formats are parsed from `"bit.value"` comma lists into linked `insn_field`s and a per-bit lookup table; includes can inject more table content; model records are interleaved in the same input stream.
- Risks/study notes: sorting uses `fields->value`, so constant-field encoding is semantically important; many globals make the loader stateful; parsing is strict and aborts on malformed table syntax.
