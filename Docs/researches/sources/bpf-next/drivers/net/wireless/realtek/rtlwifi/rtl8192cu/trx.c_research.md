# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.c`
- Purpose: CU USB transport RX/TX implementation: endpoint discovery/mapping, RX descriptor parsing and dispatch, simple USB TX aggregation hooks, and USB TX descriptor construction/checksum.
- Important symbols: `rtl8192cu_endpoint_mapping()` plus helpers decide queue-to-endpoint layout from chip registers; `rtl8192cu_mq_to_hwq()` and `_rtl8192cu_mq_to_descq()` map mac80211 queues to hardware/descriptor queues; `rtl92cu_rx_query_desc()` parses RX descriptors; `_rtl_rx_process()` strips descriptors and calls `ieee80211_rx()`; `rtl92cu_tx_fill_desc()` builds USB TX descriptors and appends checksum via `_rtl_tx_desc_checksum()`.
- Dependencies: USB core state (`rtl_usb`, URBs, endpoints), shared 8192C RX signal translation from `mac.c`, local descriptor helpers from `trx.h`, and FW-common queue/rate constants.
- Integration role: concrete transport bridge between mac80211 frames and USB bulk URBs for the CU variant.
- Risks: endpoint configuration validation is strict and returns `-EINVAL` if probed endpoint count mismatches runtime register state; `_rtl_rx_process()` contains a suspicious pointer expression `rxdesc + RTL_RX_DESC_SIZE` where `rxdesc` is `__le32 *`, so the unit is 32-bit words, not bytes; TX post/cleanup hooks are effectively stubs.
- Study notes: compare closely with `rtl8192ce/trx.c` to isolate transport-specific behavior; the USB descriptor checksum path is CU-specific and absent from the PCIe variant.
