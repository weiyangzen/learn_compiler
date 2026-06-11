# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/mcu.c`
- Purpose: MCU protocol implementation for MT7921, including response parsing, unsolicited event handling, firmware capability/CLC loading, channel/ROC/BSS/STA config, beacon offload, RSSI monitor, sniffer, EEPROM access, suspend helpers, and firmware boot.
- Important symbols: `mt7921_mcu_parse_response()`, `mt7921_mcu_rx_event()`, `mt7921_run_firmware()`, `mt7921_mcu_get_nic_capability()`, `mt7921_load_clc()`, `mt7921_mcu_set_chan_info()`, `mt7921_mcu_sta_update()`, `mt7921_mcu_uni_add_beacon_offload()`.
- Dependencies: mt76 MCU messaging core, firmware trailer/region formats, connac2 helpers, tracepoints, and many struct definitions from `mcu.h`/`mt7921.h`.
- Integration role: firmware control plane for almost every high-level feature: initialization, regulatory limits, scan/ROC, PM, logging, event ingestion, offloads, and capability discovery.
- Risks: protocol parsing is command-specific and layout-sensitive; CLC parsing walks firmware-embedded variable-length blobs and can fail hard on malformed sizes; unsolicited event classification depends on exact `eid/ext_eid/seq/option` handling.
- Study notes: divide it into four parts: response parsing, unsolicited events, firmware bootstrap/capability loading, and feature commands. The CLC path is especially important for regulatory behavior.
