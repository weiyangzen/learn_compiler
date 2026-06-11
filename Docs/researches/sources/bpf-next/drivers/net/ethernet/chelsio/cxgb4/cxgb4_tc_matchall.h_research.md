# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.h`
- Purpose: per-port state definitions and prototypes for tc matchall offload.
- Important symbols: `enum cxgb4_matchall_state`; `struct cxgb4_matchall_egress_entry` tracks hardware traffic class and cookie; `struct cxgb4_matchall_ingress_entry` tracks per-family filter tids/specs, mirror VI, and aggregate stats; `struct cxgb4_tc_matchall` owns the per-port table.
- Dependencies: `net/pkt_cls.h`, `CXGB4_FILTER_TYPE_MAX`, `struct ch_filter_specification`.
- Integration role: shared storage used by matchall setup/teardown and adapter cleanup paths.
- Risks: ingress state aggregates multiple filters behind one cookie, so destroy/stats assume those arrays remain coherent.
- Study notes: this header makes the split between ingress filter-based offload and egress traffic-class offload explicit.
