# Research: sources/bpf-next/net/sunrpc/xprtmultipath.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtmultipath.c`
Purpose: manages `rpc_xprt_switch`, a collection of transports used for multipath/failover, plus iterator policies for singular, round-robin, list-all, and offline traversal.

Important symbols/configuration:
- Switch membership: `rpc_xprt_switch_add_xprt`, `rpc_xprt_switch_remove_xprt`, internal locked variants.
- Switch allocation/lifetime: `xprt_switch_alloc`, `xprt_switch_get`, `xprt_switch_put`, `xprt_switch_free`.
- Main-xprt lookup: `rpc_xprt_switch_get_main_xprt`.
- Iterator API: `xprt_iter_init`, `xprt_iter_init_listall`, `xprt_iter_init_listoffline`, `xprt_iter_get_next`, `xprt_iter_destroy`.
- Policy ops tables: `rpc_xprt_iter_singular`, `rpc_xprt_iter_roundrobin`, `rpc_xprt_iter_listall`, `rpc_xprt_iter_listoffline`.
- Selection helpers: `xprt_switch_find_next_entry_roundrobin`, address dedupe via `rpc_xprt_switch_has_addr`.

Dependencies/integration role:
- Built on top of `rpc_xprt` refs/state bits and integrates with sysfs setup/destruction for switches and member transports.
- Used by higher-level client logic to choose an active transport and by sysfs admin paths to inspect/remove secondary xprts.

Risks:
- Iteration is RCU-based with refcount acquisition retries; cursor validity is intentionally weak without `xprt_get`.
- Counters `xps_nxprts`, `xps_nactive`, `xps_nunique_destaddr_xprts` are partly lock-protected and partly read locklessly.
- Round-robin policy is queue-length-aware, not strict cycling.

Study notes:
- Separate “membership/lifetime” from “selection policy”.
- The round-robin chooser biases toward transports whose queue length is at or below average, which is the key behavioral detail.
