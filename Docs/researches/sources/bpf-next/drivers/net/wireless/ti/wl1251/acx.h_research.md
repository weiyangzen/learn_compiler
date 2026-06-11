# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.h`
Purpose: protocol and structure definitions for wl1251 ACX information elements, stats blocks, QoS config, memory config, filters, and event-related constants.

Important symbols/configuration: `struct acx_header` prefixes ACX payloads with command/id/length; packed structs define every firmware IE used by `acx.c`, including RX config, multicast filters, RSSI thresholds, beacon filtering, BT coexistence, memory/queue config, TSF/statistics, and ARP filtering; enums and macros define ACX IDs, defaults, thresholds, queue counts, interrupt bits, and event masks.

Dependencies: `wl1251.h`, `cmd.h`, kernel integer types, endian annotations.

Integration role: this header is the wl1251 firmware ABI description for ACX configure/interrogate operations. It is foundational for boot, command, stats, QoS, and PM code.

Risks: packed structs and numeric IDs are ABI-critical; several structures include undocumented or loosely documented fields; some constants look typo-prone or legacy-derived (`CFG_RX_FILTER_NULTI`, `STATION_WONE_INDEX`), so careful cross-checking matters.

Study notes: use this as the reference for any `wl1251_acx_*` helper. The most important pieces are `acx_header`, the RX/filter/QoS structs, memory-config structs, statistics block, and the ACX enum values near the bottom.
