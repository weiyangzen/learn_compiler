# Research: sources/bpf-next/net/ceph/crush/mapper.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crush/mapper.c`
- Purpose: implements the core CRUSH placement engine, including bucket-specific choose algorithms, retry/collision handling, workspace setup, and CRUSH rule interpretation.
- Important symbols and deps: bucket choosers (`bucket_*_choose`), fixed-point `crush_ln()` for straw2, recursive selectors `crush_choose_firstn()` and `crush_choose_indep()`, workspace initializer `crush_init_workspace()`, and top-level `crush_do_rule()`. It depends on CRUSH map/rule/bucket metadata, hash helpers, and the lookup tables from `crush_ln_table.h`.
- Integration, risks, study notes: this file is the placement-critical algorithmic core; correctness depends on negative bucket IDs indexing `map->buckets` and `choose_args`, retry counters matching rule semantics, and workspace layout matching `map->working_size`. Study `crush_do_rule()` as an interpreter over rule steps, then drill into firstn vs indep and the straw2 chooser.
