# Research: sources/bpf-next/drivers/i2c/busses/i2c-mt65xx.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mt65xx.c`
- Purpose: DMA-first MediaTek I2C master driver supporting many SoC variants through compatibility tables and per-generation register maps.
- Variant handling is centralized in `struct mtk_i2c_compatible`: it selects register offsets (`mt_i2c_regs_v1/v2/v3`), timing features (`timing_adjust`, `ltiming_adjust`), DMA handshake quirks, PMIC-path support, and max DMA address width.
- Timing logic is substantial: `mtk_i2c_set_speed()` and `mtk_i2c_calculate_speed()` derive sample/step counts and AC-timing fields from parent clock, `clock-div`, device timing flags, and parsed firmware timing constraints.
- Transfer path: `mtk_i2c_transfer()` enables regulator/clocks, optionally collapses write+read into `I2C_MASTER_WRRD`, and calls `mtk_i2c_do_transfer()`, which programs address/length/control registers, configures DMA buffers with `i2c_get_dma_safe_msg_buf()`, starts APDMA, and waits on IRQ completion.
- Dependencies/integration: DT-only platform driver, bulk clocks (`main`, `dma`, optional `pmic`/`arb`), optional bus regulator, DMA mapping, IRQ completion, and sleep callbacks that unprepare/reprepare clocks in `NOIRQ` PM.
- Risks: there is no non-DMA fallback in the main transfer path, so DMA setup/mapping issues are fatal. The restart/autorestart path is intricate (`ignore_restart_irq`, high-speed master-code handling, APDMA sync reset), making this code easy to regress when changing timing or multi-message semantics.
- Study notes: useful file for comparing SoC-variant description style in Linux drivers and for understanding how MediaTek folds electrical timing constraints into controller-specific register programming.
