# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.c

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.c`
- Purpose: implements PF Data Center Bridging control hooks for IEEE ETS/PFC/DSCP app mappings and mqprio offload.
- Important symbols: `hclge_ieee_ets_to_tm_info()` and `hclge_tm_info_to_ieee_ets()` translate between kernel DCB state and internal TM state; `hclge_ets_validate()`/`hclge_ets_sch_mode_validate()` enforce supported TSA modes and 100% ETS bandwidth sum; `hclge_setup_tc()` handles mqprio channel-mode reconfiguration.
- Dependencies: `hclge_main.h`, `hclge_dcb.h`, `hclge_tm.h`, `hnae3.h`, plus many TM/client helpers such as `hclge_tm_schd_setup_hw()`, `hclge_pause_setup_hw()`, `hclge_buffer_alloc()`, `hclge_notify_client()`, `hclge_dscp_to_tc_map()`.
- Integration role: bridges user-visible netlink/DCB operations into full hardware reprogramming sequences, including client down/uninit, TM flush, queue mapping update, RSS reinit, and client init/up.
- Risks: configuration changes are disruptive and rely on multi-step rollback; `hclge_ieee_setets()` and `hclge_setup_tc()` temporarily tear down NIC clients, so partial failures can leave state divergent between software and hardware. DSCP app updates also require careful rollback of `dcb_ieee_setapp/delapp`.
- Validation behavior: rejects unsupported TSA values, zero ETS bandwidth, non-contiguous mqprio queue offsets, non-power-of-two queue counts, tx rate settings, and TC counts above device or allocated TQP limits.
- Study notes: follow three state machines separately: IEEE ETS/PFC, DSCP-to-TC mapping, and mqprio. The repeated `notify down -> flush -> reprogram -> init/up` pattern is the core operational model.
