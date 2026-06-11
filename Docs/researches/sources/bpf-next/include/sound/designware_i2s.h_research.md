# Research: sources/bpf-next/include/sound/designware_i2s.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/designware_i2s.h`
- Purpose: platform and DMA description header for Synopsys DesignWare I2S controllers.
- Important symbols/configuration: `struct i2s_clk_config_data`; `struct i2s_platform_data` with capabilities (`DWC_I2S_PLAY`, `DWC_I2S_RECORD`, `DW_I2S_SLAVE`, `DW_I2S_MASTER`), quirk flags, DMA hooks, and clock/power-init callbacks; `struct i2s_dma_data`; register offsets `I2S_RXDMA`/`I2S_TXDMA`; channel-count constants.
- Dependencies: includes DMAEngine and Linux types; forward-declares `struct dw_i2s_dev`.
- Integration role: machine/platform glue uses this to describe controller capabilities, quirk handling, and DMA connectivity to the common driver.
- Risks: many fields are `void *` and callback-based, so type discipline lives outside the compiler. Quirk flags change register interpretation and are easy to misuse.
- Study notes: the most important split is “static hardware capabilities” vs “DMA request/setup strategy”.
