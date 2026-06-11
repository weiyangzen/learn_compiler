# Research: sources/bpf-next/include/linux/pageblock-flags.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/pageblock-flags.h`
- Pageblock-level flag/migratetype definitions and accessors.
- Important symbols/config: `enum pageblock_bits`, `NR_PAGEBLOCK_BITS`, migratetype masks, `pageblock_order` derivation from hugepage/THP config, pageblock alignment helpers, and get/set/clear APIs for migratetype and compaction-skip/isolate bits.
- Dependencies/integration: foundational for buddy allocator grouping, compaction, CMA, memory isolation, and hugepage-aware block sizing.
- Risks/study notes: `pageblock_order` is config-dependent and can be runtime-variable with variable hugepage sizes, so users must not bake assumptions about block size. Isolation uses a separate bit from migratetype, which is an important semantic distinction for offlining and CMA.
