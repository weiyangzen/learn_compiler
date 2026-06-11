# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/rfkill.c

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfkill.c`
- Purpose: ath5k hardware RF-kill GPIO handling.
- Important symbols: `ath5k_rfkill_disable()`/`ath5k_rfkill_enable()` drive the configured GPIO with EEPROM-defined polarity; `ath5k_rfkill_set_intr()` reprograms GPIO interrupt polarity based on current line level; `ath5k_is_rfkill_set()` samples the switch; `ath5k_tasklet_rfkill_toggle()` reports state through `wiphy_rfkill_set_hw_state()`.
- Dependencies: `ath5k.h`, GPIO helper methods (`ath5k_hw_set_gpio_*`, `ath5k_hw_get_gpio`), EEPROM capability fields `ee_rfkill_pin`, `ee_rfkill_pol`, and rfkill integration in cfg80211/wiphy.
- Integration role: small hardware shim between ath5k GPIOs and Linux rfkill state. `ath5k_rfkill_hw_start()` initializes from EEPROM and enables interrupt-driven updates; `ath5k_rfkill_hw_stop()` tears that down and forces radio-disabled LED behavior.
- Risks: comments note GPIO input reconfiguration can itself affect rfkill behavior, so the code intentionally avoids one obvious setup path. State depends on board EEPROM correctness.
- Study notes: polarity matters twice: when driving output and when deciding whether sampled input means “blocked.”
