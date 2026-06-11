# Research: sources/bpf-next/include/linux/phy_led_triggers.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy_led_triggers.h`
- Purpose: PHY-specific LED trigger support.
- Important symbols/config: `struct phy_led_trigger`, sizing macros for trigger names, and registration/update APIs `phy_led_triggers_register()`, `phy_led_triggers_unregister()`, `phy_led_trigger_change_speed()`.
- Dependencies/integration: enabled only with `CONFIG_LED_TRIGGER_PHY`; depends on PHYLIB and LED core.
- Risks/study notes: trigger name sizing depends on `MII_BUS_ID_SIZE` and `mdio_device.addr` field width, so ABI-visible names are tightly coupled to PHYLIB structures.
