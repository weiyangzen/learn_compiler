# Research: sources/bpf-next/drivers/i2c/busses/i2c-sh_mobile.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sh_mobile.c`
- Purpose/integration: SuperH Mobile / Renesas mobile I2C controller driver with an explicit byte-level operation state machine, optional DMA for payload movement, DT-based timing selection, and runtime PM per transfer.
- Important symbols/config: `struct sh_mobile_i2c_data` tracks adapter, timing registers, DMA state, and current message position; the transfer engine is encoded through `enum sh_mobile_i2c_op` and `i2c_op()`, with ISR branches `sh_mobile_i2c_isr_tx()` and `sh_mobile_i2c_isr_rx()`; DT match data selects `clks_per_count` and setup paths, including the `r8a7740` pad-reset workaround.
- Risks/study notes: interrupt and DMA interplay is delicate, especially the “preface” bytes before DMA takes over and `stop_after_dma` completion simulation; atomic transfers do busy polling instead of sleeping, so `pd->sr` and `SW_DONE` are central to understanding termination; bus semantics depend on `send_stop` and `I2C_M_STOP`, not just message count.
