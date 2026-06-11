# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mac.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mac.c`
- Purpose: SDIO-side interrupt control and reset/recovery for MT7921, covering WFSYS reset, bus health checks, and full MAC reset sequencing.
- Important symbols/deps: `mt7921s_enable_irq()`/`mt7921s_disable_irq()` toggle `MCR_WHLPCR`; `mt7921s_wfsys_reset()` flips `WF_WHOLE_PATH_RSTB`/`WF_SDIO_WF_PATH_RSTB`, polls `WF_RST_DONE`, then re-establishes PM ownership and patch state; `mt7921s_init_reset()` and `mt7921s_mac_reset()` drain MCU queues, stop `mt76` workers, disable IRQs, reset, then re-enable workers and rerun firmware/mac init.
- Integration/risk/study: This is the SDIO HIF recovery path that coordinates MMC/SDIO host access with `mt76` worker state. `mt7921s_card_reset()` uses global `msdio` plus global work item `sdio_reset_work`, so multi-device behavior is worth auditing, and the reset paths rely on fixed sleeps/timeouts rather than richer error recovery.
