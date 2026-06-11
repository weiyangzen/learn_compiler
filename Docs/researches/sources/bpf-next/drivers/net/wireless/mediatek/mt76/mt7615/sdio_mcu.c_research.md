# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio_mcu.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio_mcu.c`
- Purpose: implements SDIO-specific MCU transport, SDIO ownership handoff, and firmware initialization for MT7663S.
- Important symbols: `mt7663s_mcu_send_message()` fills the MCU header then queues raw MCU skbs on `MT_MCUQ_WM`; `__mt7663s_mcu_drv_pmctrl()` and `mt7663s_mcu_fw_pmctrl()` toggle SDIO FW/driver ownership via `WHLPCR`.
- Scheduler setup: `mt7663s_mcu_init_sched()` reads PSE/PLE quotas and TX descriptor word count to populate `sdio->sched`.
- Integration role: `mt7663s_mcu_init()` installs `struct mt76_mcu_ops`, ensures driver ownership, optionally restarts MCU if firmware already looks ready, loads firmware, clones/overrides `dev->mcu_ops` PM callbacks, initializes scheduler state, and marks MCU running.
- Dependencies: depends on SDIO register accessors from `../sdio.h`, common firmware loader `__mt7663_load_firmware()`, and message framing from `mt7615_mcu_fill_msg()`.
- Risks: ownership transitions are timing-sensitive and guarded by polling; failure leaves PM state bits inconsistent and can block all later SDIO traffic.
- Study notes: the split between `dev->mt76.mcu_ops` and `dev->mcu_ops` matters: the former is transport framing, the latter is high-level command family operations.
