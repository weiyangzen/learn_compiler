# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/eeprom.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/eeprom.c`
Purpose: shared `mt76` EEPROM/device-tree power-limit support. It loads EEPROM bytes from DT inline data (`mediatek,eeprom-data`), MTD (`mediatek,mtd-eeprom`), or NVMEM (`eeprom` cell), overrides MAC address via `of_get_mac_address`, and derives per-channel/per-rate TX power tables from DT `power-limits` nodes.

Important symbols/configuration: `mt76_get_of_data_from_mtd`, `mt76_get_of_data_from_nvmem`, `mt76_find_power_limits_node`, `mt76_find_channel_node`, `mt76_get_rate_power_limits`, `mt76_eeprom_init`; behavior depends on `CONFIG_MTD`, `CONFIG_OF`, `CONFIG_NL80211_TESTMODE`, and `big-endian` DT property. Integration role: used by chip drivers to populate `dev->eeprom`, MAC address, and `struct mt76_power_limits` before radio registration.

Risks/study notes: MTD path trusts DT offsets/lengths and only does minimal size validation; power-limit parsing is data-driven and easy to misread because RU/path arrays use packed count-prefixed layouts and chipset-specific backoff indexing (`is_mt799x`). `mt76_eeprom_init` returns `!mt76_get_of_eeprom(...)`, so success is `1` rather than conventional `0`, which callers must handle carefully.
