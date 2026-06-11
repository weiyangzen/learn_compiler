# Research: sources/bpf-next/include/net/net_debug.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/net_debug.h`
Purpose: common netdevice/netif logging helpers and debug macros. Important symbols are printk-style function declarations, once-only wrappers, `netdev_dbg`/`netif_dbg` variants with dynamic-debug and `DEBUG` gating, and `DEBUG_NET_WARN_*` config-aware assertions. Dependencies are `struct net_device`, bug/kern-level headers, and dynamic debug support; integration role is consistent logging API for drivers and networking core. Risks/study notes: many debug macros compile to dead code when disabled, so side effects in arguments would be dangerous; `*_once` state uses static `.data..once` storage.
