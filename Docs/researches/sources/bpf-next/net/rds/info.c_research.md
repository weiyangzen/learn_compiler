# Research: sources/bpf-next/net/rds/info.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/info.c`
- Purpose: fixed-record `getsockopt` snapshot framework for RDS information sources, with pinned user pages and an iterator abstraction.
- Important symbols: `rds_info_register_func`/`rds_info_deregister_func` maintain an optname-to-callback table; `rds_info_copy` writes across pinned user pages with `kmap_atomic`; `rds_info_getsockopt` validates user buffer, pins pages, invokes a registered producer, and returns either element size or `-ENOSPC`.
- Dependencies/integration/risks: shared infrastructure for transport/core stats and info dumps; relies on callbacks filling `struct rds_info_lengths`; risks are pinning large user buffers and the direct array index `optname - RDS_INFO_FIRST`, which assumes callers are prevalidated.
