# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_matchall.c`
- Purpose: handles TC `matchall` offload, specifically mirror-to-port via Prestera SPAN.
- Important symbols/config: `prestera_mall_replace()` only accepts a single `FLOW_ACTION_MIRRED` action on `ETH_P_ALL`, validated for Prestera destination ports and chain-0 offload eligibility; block-local `mall.prio_min/max/bound` tracks installed rule ordering.
- Dependencies: flow block state, flower priority query (`prestera_flower_prio_get()`), SPAN rule add/delete helpers, Linux `tc_cls_matchall_offload`.
- Integration role: classifier backend invoked from `prestera_flow.c`; programs mirror/span behavior for every bound port in the shared flow block.
- Risks: only one narrow matchall form is supported; replace installs SPAN on all bindings and manually rolls back on partial failure; any unbind path in `prestera_flow.c` destroys the block’s matchall state globally.
- Study notes: priority checks are asymmetric with flower depending on ingress vs egress, preserving a hardware-imposed ordering between mirror rules and ACL/classifier rules.
