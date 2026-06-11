# Research: sources/bpf-next/drivers/net/wireless/admtek/Kconfig

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireless/admtek/Kconfig`
Purpose: vendor menu and device option for ADMtek hardware. Important config: `WLAN_VENDOR_ADMTEK`, `ADM8211` tristate depending on `MAC80211 && PCI`, selecting `CRC32` and `EEPROM_93CX6`.
Dependencies/integration: build-time contract for `adm8211.c`. Risks/study notes: driver support is narrowly for ADM8211-family 802.11b PCI/CardBus hardware; help text notes same retail model numbers may hide other chipsets.
