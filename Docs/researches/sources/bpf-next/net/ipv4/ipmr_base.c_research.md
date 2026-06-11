# Research: sources/bpf-next/net/ipv4/ipmr_base.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/ipmr_base.c`
- Purpose: shared multicast-routing helpers used by IPv4 and IPv6 implementations, mainly table allocation/free, generic MFC lookup helpers, seq-file iteration, netlink dump helpers, and route serialization.
- Important symbols: `vif_device_init()` initializes common VIF fields except publishing `dev`; `mr_table_alloc()` / `mr_table_free()` wrap common table lifecycle and rhashtable setup/async teardown; `mr_mfc_find_parent()`, `mr_mfc_find_any_parent()`, and `mr_mfc_find_any()` implement lookup variants; `mr_fill_mroute()` serializes MFC state to rtnetlink; `mr_table_dump()` / `mr_rtm_dumproute()` / `mr_dump()` provide generic dump/notification walkers.
- Dependencies: `linux/mroute_base.h`, `rhltable`, `RCU`, seq-file, rtnetlink attribute builders, and the caller-supplied `mr_table_ops` callbacks/data.
- Integration role: `ipmr.c` supplies IPv4-specific hash parameters, table insertion callback, timer callback, and fill wrappers; shared code centralizes logic so IPv4 and IPv6 multicast routing expose similar dump/find behavior.
- Risks: lookup helpers assume caller-side locking/RCU context; `mr_fill_mroute()` returns `-ENOENT` for unresolved entries and callers must treat that specially; async `queue_rcu_work()` teardown means readers may observe tables until grace periods/work completion finish.
- Study notes: this file is the abstraction boundary. If `ipmr.c` looks large, many generic behaviors reduce to calls into these helpers.
