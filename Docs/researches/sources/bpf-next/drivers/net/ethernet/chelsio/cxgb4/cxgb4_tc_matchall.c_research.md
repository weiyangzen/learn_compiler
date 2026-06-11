# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.c`
- Purpose: offloads two tc matchall cases: ingress matchall using hardware filters plus optional mirroring, and egress matchall using scheduler/policer traffic classes.
- Important symbols: `cxgb4_policer_validate()` constrains police actions; `cxgb4_matchall_egress_validate()` checks only one police action, link-rate bounds, and queue/class conflicts; `cxgb4_matchall_alloc_tc()/free_tc()` allocate scheduler classes and bind all queues; ingress path uses `cxgb4_matchall_mirror_alloc()`, `cxgb4_matchall_add_filter()`, and dual filter creation for IPv4/IPv6 (`CXGB4_FILTER_TYPE_MAX`); public entry points are `cxgb4_tc_matchall_replace()/destroy()/stats()`.
- Dependencies: scheduler API from `sched.h`, filter API, tc flower action parser (`cxgb4_process_flow_actions` / `cxgb4_validate_flow_actions`), mirror helpers, link speed query `t4_get_link_params()`.
- Integration role: reuses flower action translation for ingress matchall while separately using the Chelsio scheduler subsystem for egress policing.
- Risks: ingress allocates one filter per address family and keeps state in per-port arrays, so partial failure cleanup must remain correct; egress assumes all queues on the port can be rebound to one class; stats aggregate counters from multiple ingress filters and only support the ingress offload case in `stats()`.
- Study notes: matchall is not a generalized classifier here; it is two special-purpose offload paths with strict action constraints.
