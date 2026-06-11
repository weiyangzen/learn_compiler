# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.c

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.c`
- Purpose: mixed utility layer for debug-info export, firmware init/shutdown, management-frame parsing/indication, station-list bookkeeping, TDLS command gating, histogram tracking, DMA-aligned skb allocation, and fw-dump trigger.
- Important symbols/configuration: `items[]` is the debug-info field map used by `mwifiex_debug_info_to_buffer()`; `mwifiex_process_mgmt_packet()` strips proprietary framing/address4 and feeds cfg80211; `mwifiex_add_sta_entry()/mwifiex_del_sta_entry()/mwifiex_del_all_sta_list()` maintain `sta_list`; `mwifiex_is_send_cmd_allowed()` blocks commands during TDLS switching/off-channel; histogram helpers update `priv->hist_data`; `mwifiex_alloc_dma_align_buf()` allocates aligned skbs.
- Dependencies: cfg80211 MLME/mgmt RX APIs, station/TDLS structures, reorder/BA tables, adapter debug struct, and skb allocation primitives.
- Integration role: shared “glue” code used across STA, uAP, TDLS, and bus layers.
- Risks: `mwifiex_get_sta_entry()` assumes caller has appropriate locking in some paths but is also called under other wrappers; mgmt parsing mutates skb contents in place and depends on frame layout; debug buffer formatting uses raw offset tables and unaligned reads, so structure drift matters.
- Study notes: this file is important because many subsystems rely on it for the small but central primitives: mgmt indication, station lookup, TDLS gating, and aligned buffer allocation.
