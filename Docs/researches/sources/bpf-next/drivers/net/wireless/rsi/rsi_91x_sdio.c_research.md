# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio.c`
- Purpose: SDIO transport driver: probe/remove, register and block I/O, card reset/reinit, firmware/register access, RX interrupt wiring, and PM hooks.
- Important symbols/config: module param `dev_oper_mode`, low-level CMD52/CMD53 helpers, `rsi_reset_card()`, `rsi_sdio_*register*()`, `rsi_sdio_host_intf_write_pkt()`, `rsi_probe()`, `rsi_disconnect()`, PM handlers (`rsi_suspend`, `rsi_resume`, `rsi_freeze`, `rsi_thaw`, `rsi_restore`), and `sdio_host_intf_ops`.
- Integration role: instantiates the common RSI core via `rsi_91x_init()`, fills `adapter->host_intf_ops`, starts the SDIO RX thread, claims IRQs, and invokes `rsi_hal_device_init()`. Reinit for hibernate/resume is exposed through `host_intf_ops->reinit_device`.
- Dependencies: MMC/SDIO kernel APIs, common driver init/deinit from `rsi_91x_main.c`, RX thread from `rsi_91x_sdio_ops.c`, mac80211 detach helpers, and HAL init/reset helpers.
- Risks: reset/reinit logic directly manipulates MMC host/card state and assumes specific controller behavior, including timeout semantics after reset. The PM path mutates `fsm_state` aggressively; correctness depends on later reinitialization completing cleanly.
- Study notes: focus on `rsi_probe()` for normal bring-up, `rsi_sdio_reinit_device()` for resume, and `rsi_reset_chip()` for hard reset/watchdog programming.
