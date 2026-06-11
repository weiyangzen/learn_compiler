# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_tc.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_tc.c`
- Purpose: TC offload implementation for flower filters, ingress/egress `matchall`, policing, mirroring/multicast, queue steering, marks, and HTB handoff.
- Important symbols: `otx2_get_txschq_rate_regval()` encodes scheduler rate/burst registers; `otx2_tc_prepare_flow()` translates Linux flow dissector keys into `npc_install_flow_req`; `otx2_tc_parse_actions()` maps TC actions to NIX/NPC actions; `otx2_tc_update_mcam_table_*()` maintain ordered MCAM priorities.
- Dependencies: Linux TC/flow APIs, mailbox helpers, CN10K policer helpers, QoS helpers, and many device capability flags (`OTX2_FLAG_*`, `is_cn20k()`, `is_dev_otx2()`).
- Integration role: it is the main control-plane bridge from `ndo_setup_tc` into NPC MCAM programming and scheduler/policer configuration.
- Risks: many feature combinations are explicitly unsupported; behavior depends heavily on platform generation. The mark flag cleanup in `otx2_tc_del_flow()` looks suspicious because `OTX2_FLAG_TC_MARK_ENABLED` is cleared when `refcount_dec_and_test()` is false, which is the opposite of the “last user removed” case.
- Study notes: follow add/delete lifecycle via `otx2_tc_add_flow()` and `otx2_tc_del_flow()`; the CN20K paths diverge early and should be read separately from legacy MCAM reshuffling.
