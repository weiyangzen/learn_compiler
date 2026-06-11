# Research: sources/bpf-next/drivers/md/bcache/util.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/util.c`
- Purpose: Miscellaneous helpers shared across bcache: human-readable numeric parsing/printing, UUID parsing, time statistics, rate limiting, and BIO page/vector helpers.
- Important symbols/configuration: `STRTO_H` generates suffixed-size parsers supporting `k/m/g/...` multipliers; `bch_hprint()` formats scaled values for sysfs; `bch_parse_uuid()` tolerates punctuation while extracting hex nybbles; `bch_time_stats_update()` maintains EWMA-ish timing stats; `bch_next_delay()` implements bounded rate pacing; `bch_bio_map()` and `bch_bio_alloc_pages()` prepare bios for mapped buffers/pages.
- Dependencies/integration: Used by sysfs formatting/parsing, writeback pacing, metadata I/O, and general utility paths. Depends on block-layer bio internals and `local_clock()`.
- Risks: The numeric parsers are strict about trailing characters and overflow, which is good for ABI hygiene but easy to misuse. `bch_bio_map()` intentionally touches `bio->bi_io_vec`/`bi_vcnt` directly, so callers must honor its “fresh bio / empty bvec table” precondition.
- Study notes: This file supplies several small but ABI-visible behaviors, especially size-suffixed sysfs inputs and `bch_hprint()` output formatting.
