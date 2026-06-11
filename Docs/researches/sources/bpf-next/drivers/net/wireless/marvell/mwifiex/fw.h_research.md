# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/fw.h

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/fw.h`
- Purpose: the firmware/driver wire-format contract for `mwifiex`. It defines packed command, event, TLV, Tx/Rx descriptor, scan, key, power-save, TDLS, dump, and association/ad-hoc structures plus command/event IDs and capability bitmaps.
- Important symbols/configuration: `HostCmd_CMD_*` command IDs, `EVENT_*` event IDs, `TLV_TYPE_*` TLV IDs, `MWIFIEX_AUTO_IDX_MASK`/`MWIFIEX_DELETE_MASK` for management IE slots, capability helpers like `ISSUPP_11NENABLED`, `ISSUPP_11ACENABLED`, `GET_FW_DEFAULT_BANDS`, and transport constants like `INTF_HEADER_LEN`, `FIRMWARE_READY_*`, buffer sizes, and power-save enums.
- ABI relevance: almost every struct is `__packed` and uses explicit endian types (`__le16`, `__le32`, `__be16`), so layout is part of the firmware ABI. `adhoc_bss_desc` explicitly warns not to add fields because firmware consumes its exact binary layout.
- Dependencies: pulls Linux WLAN/Ethernet types (`ethhdr`, `ieee80211_*`, `cfg80211_*`, `NL80211_*`, key-size macros) and is consumed by command builders/parsers in `join.c`, `init.c`, and the rest of the driver through `main.h`.
- Integration role: central source of truth for host commands (`host_cmd_ds_command` union), Rx/Tx descriptors (`txpd`, `rxpd`), scan TLVs, key material formats, and host-sleep / firmware-dump plumbing.
- Risks/study notes: this file is dense with duplicated protocol concepts in different generations (`key_material` vs `_v2`, scan vs ext-scan, UAP vs STA descriptors). Review all flexible-array members and length fields together; most bugs here would be endian, packing, or size-miscalculation bugs rather than pure control-flow issues.
