# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/acx.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/acx.c`
Implements the common ACX command layer used by multiple TI chip families. It covers power-save/wakeup, TX power, feature config, memory map/config, receive interrupt thresholds, multicast filters, RTS/frag thresholds, beacon filtering, connection monitoring, soft-Gemini/BT coexistence, event masks, rate policies, WMM AC/TID config, keepalive, RSSI/SNR triggers, HT capabilities/information, BA session setup, TSF query, FM coexistence, rate-management tuning, hangover tuning, RX filters, and more. Dependencies are broad: common `wl->conf`, `wl12xx_vif`, many firmware ABI structs from `acx.h`, and lower-driver hw-op callbacks for rate masks and some configure paths. Risks/study notes: this file is configuration heavy and largely trusts `wl->conf`; many functions allocate tiny packed payloads and must preserve exact firmware field layouts and endian conversions.
