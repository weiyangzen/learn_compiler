# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mcu.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mcu.c`
- Purpose: SDIO transport implementation for MCU messaging and firmware/driver ownership handoff.
- Important symbols/deps: `mt7921s_mcu_send_message()` fills MCU frames, adds the shared USB/SDIO header, 4-byte pads payloads, and enqueues to `mdev->q_mcu[MT_MCUQ_WM]`; `mt7921s_mcu_init()` installs `mt76_mcu_ops` and runs firmware; `mt7921s_mcu_drv_pmctrl()`/`mt7921s_mcu_fw_pmctrl()` use `readx_poll_timeout()` over PCR/mailbox state to move between driver-own and firmware-own.
- Integration/risk/study: This file is the SDIO-specific bridge between shared mt76/connac MCU logic and SDIO queueing/PM registers. It explicitly returns `-EBUSY` when `fw_assert` is set to avoid wedging the common workqueue, and the ownership handshake is timeout-sensitive.
