# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/usb.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/usb.c`
- Purpose: USB transport/frontend for CARL9170. Handles probe, firmware loading, URB lifecycle, command transport, RX/TX submission/completion, restart/reset, suspend/resume, and disconnect teardown.
- Important symbols: `carl9170_usb_probe()`, `carl9170_usb_load_firmware()`, `carl9170_usb_tx()`, `carl9170_exec_cmd()`, `__carl9170_exec_cmd()`, `carl9170_usb_rx_complete()`, `carl9170_usb_tasklet()`, `carl9170_usb_restart()`.
- Dependencies/config: Linux USB core, firmware loader, mac80211 work/tasklet helpers, CARL9170 command protocol, device state machine macros like `IS_STARTED()`/`IS_INITIALIZED()`.
- Integration role: Owns endpoint discovery and all URB anchors. RX bulk/IRQ completions feed `rx.c`; TX data completions and command completions feed `tx.c` and command waiters. Firmware boot completion is signaled via `CARL9170_RSP_BOOT` handled in `rx.c`.
- Risks: Multi-anchor state is subtle (`tx_wait`, `tx_anch`, `tx_cmd`, `tx_err`, `rx_pool`, `rx_work`, `rx_anch`). Several failure paths defer cleanup to tasklets because status handlers are not IRQ-safe. Restart logic intentionally disables sequence checking during recovery. Timeouts on synchronous commands trigger device restart.
- Study notes: Endpoint 4 may be bulk or interrupt depending on USB speed, so probe records `usb_ep_cmd_is_bulk`. RX processing is deliberately deferred out of hardirq into a tasklet-backed shadow URB pool.
