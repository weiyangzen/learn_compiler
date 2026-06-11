# Research: sources/bpf-next/lib/ts_bm.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ts_bm.c`
Purpose: Boyer-Moore implementation for the textsearch framework. It optimizes typical substring search using bad-character and good-suffix shift tables.

Important symbols/config: private state `struct ts_bm` stores normalized pattern, `bad_shift[256]`, and flexible-array `good_shift[]`; entry points are `bm_init()`, `bm_find()`, `bm_get_pattern()`, and `bm_get_pattern_len()`. `TS_IGNORECASE` uppercases the stored pattern and updates bad-shift entries for lowercase variants.

Dependencies/integration: registers itself as `bm` via `textsearch_register()` in module init and relies on `struct ts_config`/`ts_state` from the core API. Search consumes data block-by-block through `conf->get_next_block`.

Risks/study notes: the file explicitly documents a major limitation: matches spanning block boundaries are not found. `bm_init()` includes overflow-safe sizing and rejects zero-length patterns, which is important because the search starts from `patlen - 1`.
