# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.c`
- Purpose: bridge hardware radio-disable state into mac80211/rfkill and actual RF on/off control.
- Important symbols: `b43legacy_is_hw_radio_enabled()` reads different MMIO paths for pre/post-rev3 devices; `b43legacy_rfkill_poll()` powers the bus if needed, detects switch changes, updates wiphy rfkill state, and synchronizes `phy.radio_on`.
- Dependencies/integration: depends on bus power management (`ssb_bus_powerup`, `ssb_device_enable/disable`), driver status tracking, and `radio.c` turn-on/off helpers.
- Risks: early-status shortcut for old chips intentionally returns enabled to avoid faults, so callers must tolerate stale state during resume/hibernation windows.
- Study notes: this file is small but important for understanding why radio power can change outside normal init/teardown paths.
