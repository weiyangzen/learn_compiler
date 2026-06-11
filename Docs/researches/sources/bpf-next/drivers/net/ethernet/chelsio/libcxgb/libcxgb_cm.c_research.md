# Research: sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.c`
- Purpose: common Chelsio connection-management helpers shared outside `chtls`.
- Important symbols: `cxgb_get_4tuple()` decodes local/peer IP and ports from `cpl_pass_accept_req`; `cxgb_find_route()` and `cxgb_find_route6()` resolve a route and verify that the egress device belongs to the Chelsio adapter set.
- Dependencies: IPv4/IPv6 routing, neighbor lookup, and `cxgb4_lld_info` port inventory.
- Integration role: utility layer for consumers that need CPL parsing and “is this route on our adapter?” validation without reimplementing routing logic.
- Risks: `cxgb_find_route()` leaks the route if `dst_neigh_lookup()` fails because it returns `NULL` without releasing `rt->dst`; callers must also supply an accurate `get_real_dev()` for stacked devices like VLANs.
- Study notes: the route helpers are conservative: they reject routes whose resolved device is not one of the adapter’s ports unless it is loopback.
