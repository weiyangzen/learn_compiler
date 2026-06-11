# Research: sources/binutils-gdb/sim/ppc/ld-decode.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-decode.h`
- Purpose: declarations and extensive format documentation for decode-rule tables.
- Important symbols: `decode_special_type`, `decode_gen_type`, and `decode_table` fields like `first`, `last`, `force_*`, `special_mask/value/constant`.
- Integration role: shared schema for decode-table loading and instruction-tree expansion.
- Risks/study notes: comments are crucial because the textual table format is nontrivial; special-case rules only make sense when combined with `ld-insn.c` expansion logic.
