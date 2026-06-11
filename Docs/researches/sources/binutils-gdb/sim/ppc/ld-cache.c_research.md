# Research: sources/binutils-gdb/sim/ppc/ld-cache.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-cache.c`
- Purpose: loader for cache-rule tables used by `igen` when generating field extraction and icache handling.
- Important symbols: `cache_type_map`, `append_cache_rule`, `load_cache_table`; optional `MAIN` dump utility.
- Dependencies: `table.h` table parser, `misc.h`, `lf.h`, `dumpf.h`, `ld-cache.h`.
- Integration role: converts textual rule rows into linked `cache_table` records consumed by generator backends and `load_insn_table`.
- Risks/study notes: `hi_bit_nr` is accepted by `load_cache_table` but unused; empty strings become `NULL` for `type_def`/`expression`, so downstream code must interpret nullability correctly.
