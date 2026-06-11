# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/bus.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus.h`
- Purpose: common bus abstraction across SDIO and SPI.
- Important symbols: abstract register IDs `WFX_REG_*`, and `struct wfx_hwbus_ops` with copy, IRQ subscription, lock/unlock, alignment, and wakeup hooks. It also exports `wfx_sdio_driver` and `wfx_spi_driver`.
- Integration/risk/study notes: this is the key separation line between transport code and core driver logic. Risk is that core code assumes alignment/locking semantics that each bus backend must implement correctly.
