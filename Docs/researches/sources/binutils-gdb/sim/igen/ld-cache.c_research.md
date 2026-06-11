# Research: sources/binutils-gdb/sim/igen/ld-cache.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-cache.c`
- Purpose: loads legacy standalone cache-rule tables into `cache_entry` lists.
- Important symbols: `load_cache_table`, local enum field indexes, and `cache_type_map`.
- Dependencies/config: uses the generic `table_*` reader, `filter_parse`, and `name2i`; stores results in the `cache_entry` structure defined in `ld-insn.h`.
- Integration role: optional input path consumed by `igen.c -k` and attached to the loaded ISA for later icache/semantic generation.
- Risks/study notes: the expression field concatenates trailing columns with `" : "`, so input formatting beyond the fixed header is preserved loosely rather than structurally parsed.
