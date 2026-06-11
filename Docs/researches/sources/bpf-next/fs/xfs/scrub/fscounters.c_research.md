# Research: sources/bpf-next/fs/xfs/scrub/fscounters.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/fscounters.c`
- Purpose: scrubs global filesystem summary counters by computing expected values from in-core per-AG / realtime state and comparing them against percpu counters, optionally under freeze.
- Important symbols/config: `XCHK_FSCOUNT_MIN_VARIANCE`, warmup path `xchk_fscount_warmup`, freeze helpers `xchk_fscounters_freeze` / cleanup, aggregation `xchk_fscount_aggregate_agcounts`, realtime counting behind `CONFIG_XFS_RT`, and comparator `xchk_fscount_within_range`.
- Dependencies/integration: depends on per-AG initialization (`xfs_perag_*`), AG header reads, btree counting for pre-`lazysbcount`, realtime bitmap queries, percpu counters, and scrub state flags such as `XCHK_TRY_HARDER`, `XFS_SCRUB_IFLAG_REPAIR`, `INCOMPLETE`, `CORRUPT`. Setup may enable `XCHK_FSGATES_DRAIN` and can freeze/thaw the superblock.
- Risks/study notes: this code explicitly tolerates racing updates unless the fs is frozen; `-EDEADLOCK` signals “try again under stronger stabilization”. Negative counter readings are treated differently depending on freeze state. The aggregation path must mark scrub incomplete on partial failures to prevent repair from acting on incomplete totals.
