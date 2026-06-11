# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc.h`
Defines the in-memory model for TC offload state. Important symbols are `struct efx_tc_action_set`, `struct efx_tc_match_fields`, `struct efx_tc_encap_match`, `struct efx_tc_recirc_id`, `struct efx_tc_flow_rule`, `struct efx_tc_lhs_rule`, and the top-level `struct efx_tc_state` with all hash tables, fallback/default rules, representor mport state, and counter flush tracking. It integrates `tc.c` with MAE, counters, encap, conntrack, and representor logic. Study note: many fields encode hardware constraints directly, such as `u8 recirc_id`, two-level VLAN push/pop limits, and the absence of outer L2 match fields, so this header is the best map of what the offload engine can represent.
