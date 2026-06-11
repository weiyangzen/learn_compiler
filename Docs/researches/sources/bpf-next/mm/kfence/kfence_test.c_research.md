# Research: sources/bpf-next/mm/kfence/kfence_test.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kfence/kfence_test.c`
- Purpose: KUnit suite that validates KFENCE reports by capturing console output and matching expected report fragments for OOB, UAF, corruption, invalid free/access, constructors, bulk free, RCU semantics, `krealloc`, and memcache behavior.
- Important symbols/config: `probe_console()`, `observed` line buffer, `report_matches()`, `test_alloc()`, `allocation_policy`, `KFENCE_KUNIT_CASE` macro generating default and `-memcache` variants.
- Dependencies: KUnit, tracepoint `console`, slab/kmalloc helpers, `is_kfence_address()`, `__kfence_pool`, arch override `arch_kfence_test_address`.
- Integration role: black-box validation of reporting and allocator semantics rather than internal unit tests; depends on console trace text remaining stable enough for substring matching.
- Risks: tests are timing-sensitive because they wait for sampled KFENCE allocations; they may skip or loop depending on `kfence_sample_interval`. Report matching is intentionally fuzzy but still coupled to message phrasing and symbolization.
- Study notes: `test_alloc()` is a good guide to expected external behavior of guarded allocations. `report_matches()` shows which report fields are considered contractually important.
