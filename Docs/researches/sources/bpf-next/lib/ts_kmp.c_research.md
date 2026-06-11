# Research: sources/bpf-next/lib/ts_kmp.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ts_kmp.c`
Purpose: Knuth-Morris-Pratt implementation for textsearch, designed for linear-time matching including across fragmented input. It uses a prefix table instead of BM-style shift tables.

Important symbols/config: `struct ts_kmp` with `pattern`, `pattern_len`, and `prefix_tbl[]`; `compute_prefix_tbl()`, `kmp_init()`, `kmp_find()`, and pattern accessors. `TS_IGNORECASE` uppercases comparisons and the stored pattern.

Dependencies/integration: registers as `kmp` through `textsearch_register()` and uses the same block-oriented `get_next_block` interface as other algorithms. `state->offset` is updated to the end of the matched occurrence so `textsearch_next()` can resume.

Risks/study notes: `kmp_find()` preserves `q` across blocks, which is the key reason it can match across boundaries unlike BM. Initialization carefully rejects zero-length patterns and checks allocation-size overflow for the flexible layout.
