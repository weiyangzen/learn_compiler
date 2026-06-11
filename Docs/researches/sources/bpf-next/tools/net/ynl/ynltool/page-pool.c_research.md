# Research: sources/bpf-next/tools/net/ynl/ynltool/page-pool.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/page-pool.c`
- Purpose: `ynltool page-pool stats` implementation for listing or aggregating page-pool state from the `netdev` family.
- Important symbols: `struct pp_stat`, `struct pp_stats_array`, `find_ifc()`, `aggregate_device_stats()`, dual plain/JSON printers, and `find_pool_stat_in_list()` for joining pool info with stats by pool ID.
- Dependencies: `ynl.h`, generated `netdev-user.h`, `main.h`, `<net/if.h>`.
- Integration role: higher-level analysis/reporting layer on top of generated `netdev_page_pool_get_dump()` and `netdev_page_pool_stats_get_dump()` APIs.
- Risks/study notes: `find_ifc()` grows the array with `reallocarray()` but never checks for allocation failure before dereferencing; new slots rely on zero-initialized initial allocation and implicit overwrite of only `ifc`. Group-by semantics are command-local (`device` vs per-pool/zombies), not enforced by kernel output.
