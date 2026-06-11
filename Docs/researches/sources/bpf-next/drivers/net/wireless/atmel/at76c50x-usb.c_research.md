# Research: sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.c`
- **Purpose:** Legacy USB WLAN driver for Atmel AT76C503/505-family devices, bridging USB control/bulk transfers, firmware download, and `mac80211` station-mode operations.
- **Important symbols/config:** `dev_table` maps many USB IDs to `enum board_type`; `firmwares[]` + `MODULE_FIRMWARE()` define per-board blobs; debug mask `at76_debug` gates extensive trace paths; DFU constants/states drive internal firmware download; `hw_rates`, `at76_rates`, `at76_channels`, and `at76_supported_band` define the exposed 2.4 GHz capabilities.
- **Core flow:** `at76_probe()` loads/parses firmware (`at76_load_firmware()`), decides whether internal/external firmware must be downloaded, allocates `struct at76_priv`, then initializes MAC address/HW config and registers a `mac80211` device. Runtime TX/RX uses bulk URBs: `at76_mac80211_tx()` prepends an Atmel TX header, `at76_rx_tasklet()` strips the Atmel RX header and forwards frames via `ieee80211_rx_irqsafe()`.
- **Dependencies/integration:** Depends heavily on USB core (`usb_control_msg`, URBs), firmware loader, LED trigger API, cfg80211/mac80211, and packed protocol/layout definitions from `at76c50x-usb.h`. It integrates as a `usb_driver` and exposes one `NL80211_IFTYPE_STATION` interface.
- **Behavioral notes:** Device startup is split across firmware state machines (`at76_usbdfu_download()`, `at76_load_internal_fw()`, `at76_load_external_fw()`), post-start MIB programming (`at76_set_*` helpers), and scan/join workqueues (`at76_hw_scan()`, `at76_join()`, `at76_work_join_bssid()`).
- **Risks:** Very old security model: only WEP key handling is visible; many vendor/board-specific assumptions are hardcoded; several paths ignore return values or always return `0` to mac80211 (`start`, `hw_scan`, `join`-adjacent code), which can hide failures; promiscuous filter state is updated from an atomic callback with an explicit locking caveat; scan frequency is guessed heuristically from beacon/probe IEs.
- **Study notes:** Good entry points are `at76_probe()`, `at76_startup_device()`, `at76_mac80211_tx()`, `at76_rx_tasklet()`, and the MIB helpers. The driver uses a firmware-first device model, not PCI-style register programming.
