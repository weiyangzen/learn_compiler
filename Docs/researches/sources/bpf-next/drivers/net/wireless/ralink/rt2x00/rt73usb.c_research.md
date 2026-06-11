# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.c

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.c`
- Purpose: device-specific USB driver logic for RT2571/RT2671: register/RF/BBP access, EEPROM validation, firmware loading, radio init/state changes, crypto key programming, mac80211 hooks, RX/TX descriptor handling, beacon handling, and link tuning.
- Important symbols: `rt73usb_bbp_*`, `rt73usb_rf_write`, `rt73usb_config_*`, `rt73usb_init_registers`, `rt73usb_init_bbp`, `rt73usb_write_tx_desc`, `rt73usb_fill_rxdone`, `rt73usb_probe_hw`, `rt73usb_rt2x00_ops`, `rt73usb_mac80211_ops`, RF tables `rf_vals_*`.
- Dependencies/integration: sits on `rt2x00` core plus `rt2x00usb` transport helpers, mac80211 callbacks, USB vendor requests, EEPROM/BBP/RF definitions from `rt73usb.h`, and Linux firmware loading.
- Risks: heavy reliance on magic register sequences, timing (`udelay/msleep`), and packed on-device formats; hardware crypto/key-slot bookkeeping is manual. Visible bug risk: LED init in `rt73usb_init_eeprom()` appears to reuse `value` from RF type when checking/storing LED mode instead of extracting `EEPROM_LED_LED_MODE`.
- Study notes: good entry points are probe path (`validate_eeprom` -> `init_eeprom` -> `probe_hw_mode`), power/radio path (`set_device_state`/`enable_radio`), and data path (`write_tx_desc`/`fill_rxdone`).
