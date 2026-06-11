# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_halinit.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_halinit.c`
- Purpose: SDIO-specific power-on/power-off, full hardware init/deinit sequencing, queue/page layout, interrupt setup, efuse parsing, and SDIO-specific `SetHwReg`/`GetHwReg` wrappers.
- Important symbols: `CardEnable`, `_InitPowerOn_8723BS`, `_InitQueueReservedPage`, `rtl8723bs_hal_init`, `rtl8723bs_hal_deinit`, `ReadAdapterInfo8723BS`, `SetHwReg8723BS`, `GetHwReg8723BS`.
- Dependencies/integration: orchestrates firmware download, MAC/BB/RF config, LLT init, IQK/LCK, BT coexist setup, and SDIO interrupt/page bookkeeping. It is the main entry point for bringing the device up.
- Risks/study notes: side effects are broad even in info-read paths (`_ReadAdapterInfo8723BS` may power on/off the card); heavy use of hard-coded register values and blocking polls; `SetHwReg8723BS` has a visible no-op `HW_VAR_RXDMA_AGG_PG_TH` case that reads the value but does not program hardware.
