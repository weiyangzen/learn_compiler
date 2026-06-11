# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_offload.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_offload.c`
- Purpose: translates TC flower rules into PPE FOE entries and manages their lifetime/statistics in the driver flow table.
- Important symbols/config: `mtk_flow_data` scratch model; `mtk_flow_ht_params`; builders `mtk_flow_set_ipv{4,6}_addr`, `mtk_flow_offload_mangle_eth`, `mtk_flow_mangle_{ports,ipv4}`, `mtk_flow_set_output_device`; command handlers `mtk_flow_offload_{replace,destroy,stats,cmd}`; TC glue `mtk_eth_setup_tc*`.
- Dependencies: Linux `flow_offload`, `pkt_cls`, DSA, and WED via `mtk_wed.h`; relies on PPE entry setters from `mtk_ppe.c` and device topology helpers like `dev_fill_forward_path()`.
- Integration role: user-visible hardware flow offload path for ingress clsact/flower rules, including bridge flows, VLAN/PPPoE tags, DSA tagging, and optional WDMA/WED steering.
- Risks/study notes: support matrix is narrow by design, requiring `FLOW_DISSECTOR_KEY_META`, ingress binder, specific actions, and valid rewritten Ethernet addresses; WED flow refcounting is coupled to output device resolution; bridge offload and routed/NAT offload take different FOE construction paths.
