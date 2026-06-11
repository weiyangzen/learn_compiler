# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.c`
- Purpose: receive path implementation, from firmware RX descriptors through host buffer reads, SKB construction, rx status population, deferred delivery, and WoWLAN RX filter programming helpers.
- Important symbols/configuration: `wlcore_rx()` batches reads from firmware RX descriptors into `wl->aggr_buf`; `wl1271_rx_handle_data()` parses `struct wl1271_rx_descriptor`, handles logger packets, allocates SKBs, and queues them on `deferred_rx_queue`. Alignment behavior depends on `WLCORE_QUIRK_RX_BLOCKSIZE_ALIGN` and descriptor flags.
- Dependencies: uses hw abstraction for packet length/alignment/csum prep, raw memory reads, deferred work (`netstack_work`), and rate mapping via `wlcore_rate_to_idx()`. PM-specific filter helpers call `wl1271_acx_set_rx_filter`.
- Integration role: called from `wlcore_irq_locked()` after firmware status fetch; feeds mac80211 asynchronously through `wl1271_netstack_work`.
- Risks: RX parsing trusts firmware descriptors for packet sizing and alignment, so quirk mismatches would corrupt SKB layout. Logger frames share the same path and append into a single page-backed FW log buffer, making truncation behavior relevant. `wl1271_rx_handle_data()` intentionally drops frames on allocation failure without backpressure.
- Study notes: follow descriptor fields from `rx.h`; `active_hlids` collection at the end is only for RX-streaming rearm logic, not generic RX accounting.
