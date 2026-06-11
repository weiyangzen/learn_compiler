# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_trace.h

Source group: `group-002465-eaf80bd85706`
Grouped report: `Docs/researches/groups/group-002465-eaf80bd85706_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_trace.h`
- Purpose: tracepoint definitions for HNS3 TX/RX descriptor activity and skb state. It supplies low-level observability for debugging descriptor formatting, GRO/TSO decisions, and fragmentation behavior.
- Important symbols: `DECLARE_EVENT_CLASS(hns3_skb_template)` captures skb headlen/len/frags/GSO/checksum metadata plus packed fragment sizes via `hns3_shinfo_pack()`; derived events are `hns3_over_max_bd`, `hns3_gro`, and `hns3_tso`. `TRACE_EVENT(hns3_tx_desc)` and `TRACE_EVENT(hns3_rx_desc)` dump raw descriptor words and relevant DMA addresses.
- Dependencies/integration: depends on `struct hns3_desc`, `struct hns3_enet_ring`, and `hns3_shinfo_pack()` from the datapath code. `hns3_enet.c` defines `CREATE_TRACE_POINTS` before including this header, making that file the sole tracepoint instantiation site.
- ABI/binary-tooling relevance: `DESC_NR` derives from `sizeof(struct hns3_desc) / sizeof(u32)`, so trace output mirrors raw descriptor layout and is useful for validating hardware-programming ABI without adding ad hoc printk dumps.
- Risks: tracepoints copy full descriptors and fragment arrays, so they are powerful but potentially high-volume; any layout mismatch between descriptor definitions and actual hardware expectations will also surface here as misleading traces.
- Study notes: use this file alongside `hns3_fill_skb_desc()`, `hns3_fill_desc()`, `hns3_handle_rx_bd()`, and `hns3_gro_complete()` when reconstructing why a packet was segmented, offloaded, or parsed a certain way.
