# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/init.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/init.c`
- Purpose: hardware initialization and registration path for the common MT76x0 code.
- Important symbols: `mt76x0_chip_onoff`, `mt76x0_mac_stop`, `mt76x0_init_hardware`, `mt76x0_register_device`; local routines for BBP reset, BBP init, MAC register programming, and channel-power initialization.
- Dependencies: common register tables from `initvals*.h`, MCU helper `mt76x02_mcu_function_select`, EEPROM init, PHY init, and shared mt76x02 MAC/key/WCID setup routines.
- Integration role: brings the chip from reset to a configured MAC/BBP/PHY state, then registers it with mac80211 and prepares per-band tx-power limits.
- Risks: ordering is critical; many steps assume the prior one completed successfully. Register programming is table-driven and opaque. `mt76x0_mac_stop` uses hardcoded register offsets and polling loops.
- Study notes: read as a boot sequence: power/reset, MAC tables, BBP tables, key/WCID zeroing, EEPROM load, PHY init, mac80211 registration.
