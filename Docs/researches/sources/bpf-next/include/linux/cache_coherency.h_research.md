# Research: sources/bpf-next/include/linux/cache_coherency.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cache_coherency.h`
Purpose: small registration API for drivers that provide cache maintenance operations. Important symbols are `struct cc_inval_params`, `struct cache_coherency_ops`, embedded-instance type `cache_coherency_ops_inst`, registration helpers, and the allocation macro that enforces embedded-at-offset-0 instances. Dependencies include `list.h`, `kref.h`, and `static_assert`; integration role is a pluggable registry for cache writeback/invalidate providers. Risk/study note: the allocation macro hard-requires the ops instance to be the first member, which is a strong layout contract.
