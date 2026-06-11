# Research: sources/bpf-next/drivers/bluetooth/btmtksdio.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmtksdio.c`
- Purpose: MediaTek Bluetooth-over-SDIO transport driver.
- Important symbols/configuration: `btmtksdio_data` selects firmware/chipid/runtime-PM features per device; register definitions model the MediaTek SDIO mailbox/ownership scheme; `BTMTKSDIO_*` bits track TX readiness, patch enablement, reset state, and wake handling.
- Data path: `btmtksdio_tx_packet()` prepends a MediaTek SDIO header and writes to `MTK_REG_CTDR`; `btmtksdio_rx_packet()` reads one SDIO packet from `MTK_REG_CRDR`, strips the SDIO header, trims pad bytes based on H4 packet metadata, then dispatches through `h4_recv_pkt` handlers.
- Control path: `mtk_hci_wmt_sync()` implements synchronous WMT command exchange via standard HCI traffic plus cloned vendor events; `mt76xx_setup()` and `mt79xx_setup()` reuse shared MediaTek firmware helpers from `btmtk.c`.
- Power/PM role: ownership handoff is explicit via `btmtksdio_drv_pmctrl()` and `btmtksdio_fw_pmctrl()`; runtime/system suspend call into the same ownership logic and can signal BT wakeup via `BTMTKSDIO_BT_WAKE_ENABLED`.
- Dependencies/integration: SDIO/MMC APIs, runtime PM, GPIO/DT for optional reset, HCI core, `hci_uart` receive helpers for packet metadata, and shared MediaTek code from `btmtk.h`.
- Risks: `btmtksdio_txrx_work()` loops until `int_status` clears or timeout logic triggers, and the condition is subtle; setup builds a firmware name with `btmtk_fw_get_filename()` and then immediately overwrites it with a hardcoded `snprintf()`, so the helper result is effectively ignored in that branch; reset flow manipulates PM and SDIO state while also calling `hci_reset_dev()`, which makes ordering important.
- Study notes: the key architectural idea is that SDIO transport is packet-based, but MediaTek still tunnels WMT control over normal HCI event/command flow; chip families split mainly into MT76xx vs MT79xx setup paths.
