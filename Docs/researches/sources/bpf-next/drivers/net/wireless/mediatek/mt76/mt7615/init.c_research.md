# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/init.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/init.c`
Purpose: device/PHY/wiphy initialization for MT7615-family hardware, including thermal hwmon, MAC defaults, regulatory txpower refresh, DBDC capability shaping, LED control, and secondary-PHY registration.

Important symbols/configuration:
- Thermal support: `mt7615_thermal_init()` registers `temp1_input` hwmon attribute backed by `mt7615_mcu_get_temperature()`.
- Hardware bring-up: `mt7615_init_work()` pushes EEPROM to firmware, initializes MAC/PHY, clears WTBL state, and finalizes offload capability setup.
- Wiphy shaping: `mt7615_init_wiphy()` sets queue counts, scan limits, iface combinations, supported features, antenna/stream limits, and radiotap/VHT flags.
- DBDC helpers `mt7615_cap_dbdc_enable/disable()` and `mt7615_register_ext_phy()` manage dual-band split and secondary PHY lifecycle.

Dependencies:
- mac80211/wiphy APIs, hwmon, mt76 common helpers, MCU/MAC/eeprom interfaces.
- Several chip predicates: `is_mt7615`, `is_mt7663`, `is_mt7622`.

Integration role:
- Converts low-level EEPROM/capability data into mac80211-visible hardware capabilities.
- `mt7615_init_device()` is the main runtime state constructor for works, timers, waitqueues, PM, coredump, and optional testmode hooks.

Risks:
- DBDC changes alter antenna masks and 160 MHz capabilities dynamically; ordering matters to avoid inconsistent wiphy state.
- `mt7615_wait_for_mcu_init()` gates many paths by flushing `mcu_work`; callers assume this is safe from their context.
- LED programming uses remapped physical LED registers and runtime PM references.

Study notes:
- `init_device`, `init_work`, and `register_ext_phy` are the core lifecycle trio.
- Regulatory notifier is important: txpower tables are recomputed and, with offload firmware, pushed back into firmware.
