# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/init.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/init.c`
- Purpose: device initialization beyond transport bring-up: thermal hwmon registration, regulatory/channel-domain update, MAC init, firmware/eeprom/bootstrap retry loop, and asynchronous final registration work.
- Important symbols: `mt7921_regd_update()`, `mt7921_mac_init()`, `mt7921_init_hardware()`, `mt7921_init_work()`, `mt7921_register_device()`.
- Dependencies: hwmon/thermal framework, regulatory callbacks, MCU helpers (`mt7921_mcu_set_clc`, `mt7921_mcu_set_eeprom`), common mt76/connac init utilities, and workqueue/timer infrastructure.
- Integration role: turns a transport-attached `mt792x_dev` into a registered mac80211 device, wiring work items, PM state, SAR, wiphy capabilities, and deferred firmware init.
- Risks: hardware init retries reset the chip but stop after fixed count; `init_work` logs failures and returns without rollback, so partial initialization state matters during debugging.
- Study notes: this file is the lifecycle pivot from “transport is alive” to “mac80211-visible wireless device exists”.
