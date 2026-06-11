# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/mcu.c`
- Purpose: Firmware protocol layer for MT7925, spanning MCU framing, response parsing, unsolicited event dispatch, firmware loading, regulatory/CLC setup, STA/BSS TLV builders, scan/ROC, PM/WoW, txpower, rxfilter, and assorted control commands.
- Important symbols/deps: `mt7925_mcu_parse_response()` and `mt7925_mcu_fill_message()` define the request/response contract; `mt7925_run_firmware()` loads firmware, queries NIC capability, loads CLC data, marks MCU running, and enables firmware log forwarding; large families of helpers build TLV-based commands for station records, BSS info, scan requests, ROC, power limits, deep sleep, beacon offload, and RSSI monitoring; `mt7925_mcu_rx_event()` demuxes unsolicited events into scan, ROC, TX done, coredump, HIF control, and debug log handlers.
- Integration/risk/study: This is the central firmware ABI implementation that the rest of the driver calls into. The highest-risk areas are variable-length TLV parsing plus heavy `skb_pull()` offset arithmetic, firmware-dependent async state transitions, and large request builders whose lengths and field ordering must stay aligned with `mcu.h`.
