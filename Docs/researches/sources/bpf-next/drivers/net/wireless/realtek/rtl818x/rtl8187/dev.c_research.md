# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/dev.c

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/dev.c`
Purpose: Main mac80211 USB driver for RTL8187/RTL8187B devices: probe/remove, HW init, TX/RX URBs, configuration, interface lifecycle, beaconing, and EEPROM parsing.

Important symbols/configuration:
- `rtl8187_table[]` matches supported USB IDs and tags each with `DEVICE_RTL8187` or `DEVICE_RTL8187B`.
- `rtl818x_rates[]` / `rtl818x_channels[]` seed the supported band tables copied into `priv`.
- USB register access helpers: async control-write path (`rtl8187_iowrite_async()`), PHY writer `rtl8187_write_phy()`.
- TX/RX hot paths: `rtl8187_tx()`, `rtl8187_tx_cb()`, `rtl8187_rx_cb()`, plus `rtl8187_init_urbs()` and `rtl8187b_init_status_urb()`.
- Hardware init split: `rtl8187_init_hw()` for 8187, `rtl8187b_init_hw()` for 8187B, both using RF ops selected by `rtl8187_detect_rf()`.
- mac80211 glue: `rtl8187_ops`, `rtl8187_start/stop`, `rtl8187_config`, `rtl8187_bss_info_changed`, `rtl8187_conf_tx`, multicast/filter hooks, TSF getter.
- EEPROM parsing in `rtl8187_probe()` extracts MAC, per-channel tx power, power base, ASIC revision, chip revision, and rfkill GPIO mask.

Dependencies/integration:
- Depends on USB core, eeprom_93cx6, mac80211, and local headers `rtl8187.h`, `rtl8225.h`, `rfkill.h`, optional `leds.h`.
- Uses RF backend via `priv->rf->init/stop/set_chan` and shared register map from `rtl818x.h`.
- mac80211 owns sequencing via `ieee80211_register_hw()` and `struct ieee80211_ops`.

Risks:
- Many hard-coded register addresses outside the CSR struct (`0xFFFE`, `0xFFF0`, `0xFE41`, etc.) with sparse explanation.
- TX status on non-B hardware is approximate: retry count is cumulative and later redistributed in `rtl8187_work()`.
- Probe/setup path mixes legacy chip quirks, EEPROM layout branches, and device-ID inconsistencies; easy area for regression.
- Error handling is typical kernel style but some USB control calls do not inspect return codes directly.

Study notes:
- The file has three major layers: USB transport/register access, chip-family bring-up, mac80211 integration.
- `priv->is_rtl8187b` is the main branch variable shaping queue count, init tables, tx/rx headers, and status handling.
- The comments around RTS/CTS, beacon scheduling, and retry count explain several non-obvious hardware behaviors.
