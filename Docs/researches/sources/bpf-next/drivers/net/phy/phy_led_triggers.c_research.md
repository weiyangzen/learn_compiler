# Research: sources/bpf-next/drivers/net/phy/phy_led_triggers.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_led_triggers.c`
- Purpose: register per-PHY LED triggers for link presence and negotiated speed.
- Important symbols/config: `phy_led_triggers_register`, `phy_led_triggers_unregister`, `phy_led_trigger_change_speed`; helper mapping from speed to `struct phy_led_trigger`; trigger names are formatted as `bus:addr:suffix`.
- Dependencies: LED trigger subsystem, `phy_supported_speeds()`, `phy_speed_to_str()`, and `phy->attached_dev` for diagnostics.
- Integration role: called from PHY probe/remove and from link up/down paths so userspace or LED consumers can bind LEDs to PHY link/speed state.
- Risks: if the current negotiated speed has no registered trigger, the code logs an alert and falls back to no-link trigger state; allocation/registration is multi-step and cleanup-sensitive.
- Study notes: trigger set is driven from current supported speeds, not from a fixed speed list, so capability changes directly shape exposed LED trigger names.
