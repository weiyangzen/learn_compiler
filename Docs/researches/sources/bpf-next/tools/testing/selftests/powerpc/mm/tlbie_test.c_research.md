# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/tlbie_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/tlbie_test.c`
Large concurrency stress test for a TLB invalidation/context-switch race: “rim” threads repeatedly flush/load/compare/store patterned words in disjoint chunks while a snapshot thread flips one alias read-only, copies through another alias, and checks for stores after protection changes. Important symbols are the store-pattern encoding (`THREAD_ID_BITS`, `WORD_OFFSET_BITS`, `SWEEP_ID_BITS`), shared-memory dual mappings `map1/map2`, and per-thread log files; study note is that this is a purpose-built reproducer with extensive anomaly logging rather than a simple pass/fail unit test.
