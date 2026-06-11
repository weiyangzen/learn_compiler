# Research: sources/binutils-gdb/sim/igen/ld-decode.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-decode.h`
- Purpose: defines the decode-rule file format and in-memory representation.
- Important symbols: `decode_special_type`, `decode_gen_type`, `decode_cond`, `decode_path`, `decode_path_list`, `decode_search_type`, `decode_table`, field-index enums, and loader/dump declarations.
- Dependencies/config: tightly coupled to `max_insn_bit_size` and global bit numbering conventions.
- Integration role: schema contract between decode-table text inputs, `ld-decode.c`, and `gen.c`.
- Risks/study notes: comments document more capabilities than the current loader visibly implements, so treat the header as aspirational in some areas.
