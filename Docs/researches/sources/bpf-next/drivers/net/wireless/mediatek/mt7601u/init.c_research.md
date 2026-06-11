# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/init.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/init.c`
- Purpose: MT7601U hardware bring-up/teardown and mac80211 device registration scaffolding.
- Important symbols/integration: `mt7601u_chip_onoff`, `mt7601u_init_hardware`, `mt7601u_mac_start/stop`, `mt7601u_alloc_device`, `mt7601u_register_device`; it sequences MCU init, DMA init, MAC/BBP/RF defaults, EEPROM/PHY init, workqueues, channel/rate tables, and mac80211 capabilities. Risks/study notes: init has many hard dependencies and explicit rollback labels; several comments note vendor-driver quirks, and beacon/WCID memory initialization is done via bulk register writes.
