# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.h`
- Purpose: type definitions and prototypes for flower offload state, pedit field metadata, and NAT-mode translation.
- Important symbols/config: `struct ch_tc_flower_entry` stores the programmed filter spec, stats, rhashtable node, RCU head, and hardware filter id; pedit offset macros such as `PEDIT_IP4_SRC`, `PEDIT_TCP_SPORT_DPORT`; `enum cxgb4_action_natmode_flags`; `struct cxgb4_natmode_config`.
- Dependencies: `net/pkt_cls.h`, `struct ch_filter_specification`, `enum chip_type`.
- Integration role: shared ABI between flower implementation and other tc offload code, especially matchall and any caller needing action validation helpers.
- Risks: the pedit offset constants must match Linux tc mangle header offset conventions exactly; `tc_flower_cookie` is the hash key, so cookie uniqueness is assumed externally.
- Study notes: read this header before the `.c` file to decode the pedit/NAT-mode translation tables.
