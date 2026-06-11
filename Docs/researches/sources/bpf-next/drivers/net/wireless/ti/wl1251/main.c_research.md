# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/main.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/main.c`
- Purpose: core wl1251 mac80211 driver logic: power/firmware loading, start-stop lifecycle, interrupt work, join/scan/key/filter handling, MAC/NVS/EEPROM setup, and `ieee80211_ops` registration.
- Important symbols/config: `wl1251_op_start()` powers, boots, initializes, and publishes firmware version; `wl1251_irq_work()` is the central interrupt bottom half; `wl1251_op_config()`, `wl1251_op_bss_info_changed()`, `wl1251_op_set_key()`, and `wl1251_op_hw_scan()` bridge mac80211 state to firmware commands. Static rate/channel tables define 2.4 GHz capabilities only.
- Dependencies/integration: depends broadly on `boot`, `acx`, `cmd`, `event`, `rx`, `tx`, `ps`, `debugfs`, and Linux firmware/mac80211 APIs. `wl1251_alloc_hw()` seeds all persistent state and transport-neutral work items; transport drivers call `wl1251_init_ieee80211()`.
- Risks/study notes: many operations require `wl1251_ps_elp_wakeup()` discipline, so missed sleep/wake pairing can leave the chip unavailable. IRQ handling includes a firmware-bug workaround based on RX counters, suggesting fragile host/FW synchronization. MAC sourcing falls back to a randomized Nokia OUI and writes it back to NVS, which mutates calibration data in memory.
