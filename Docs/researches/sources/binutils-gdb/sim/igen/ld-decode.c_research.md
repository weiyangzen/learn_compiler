# Research: sources/binutils-gdb/sim/igen/ld-decode.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-decode.c`
- Purpose: parses decode-rule tables into `decode_table` linked lists and provides debug dumping/helpers.
- Important symbols: `load_decode_table`, `decode_table_max_word_nr`, `set_bits`, `dump_decode_rule`, and the various `name_map` tables for rule types/generation modes/options.
- Dependencies/config: respects global overrides from `options.decode.*` and bit-layout config from `options.hi_bit_nr` / `options.insn_bit_size`. It parses rule paths, conditional masks/values, forced ranges, model/format filters, and boolean constants.
- Integration role: supplies the rule set consumed by `gen.c` to build the decode tree.
- Risks/study notes: `decode_search_type` exists in the struct/header, but this loader currently does not parse a search mode, so behavior is effectively whatever zero/default means unless set elsewhere. Path parsing builds reversed parent-linked chains with an extra root node, which matters when matching in `gen.c`.
