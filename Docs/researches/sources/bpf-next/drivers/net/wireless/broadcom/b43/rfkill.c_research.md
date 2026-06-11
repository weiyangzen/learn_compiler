# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.c`
- Purpose: hardware RF-kill polling and state synchronization between device MMIO, driver state, and mac80211/wiphy rfkill state.
- Important symbols/configuration: `b43_is_hw_radio_enabled()` reads `B43_MMIO_RADIO_HWENABLED_HI` and inverts `B43_MMIO_RADIO_HWENABLED_HI_MASK`; `b43_rfkill_poll()` is the poll callback for the hardware radio button.
- Dependencies: `b43.h` for device types, status helpers, MMIO read, power management (`b43_bus_powerup`, `b43_bus_may_powerdown`), device enable/disable, status constants, logging, and software rfkill control; cfg80211 API `wiphy_rfkill_set_hw_state`.
- Integration role: if the device is not initialized enough to read the RF state, the callback temporarily powers it up, reads the hardware bit, updates `dev->radio_hw_enable`, informs the wiphy, and keeps software state (`dev->phy.radio_on`) aligned via `b43_software_rfkill()`.
- Risks: this path runs under `wl->mutex` and conditionally powers hardware up/down in a polling context, so ordering matters. The code assumes `wl->current_dev` is valid. Hardware/software rfkill divergence is handled, but only after state-change detection.
- Study notes: the hardware bit is inverted: masked means disabled. Also note the distinction between “hardware button state” and “software radio state”; the function reconciles them but tracks them separately.
