# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.h

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.h`
- Purpose: shared hardware ABI and driver-internal structures for HLCDC/XLCDC.
- Important symbols: large register/bit macro set for layer/common/XLCDC blocks; `struct atmel_hlcdc_layer_cfg_layout`, DMA descriptor layout `struct atmel_hlcdc_dma_channel_dscr`, layer/plane/controller structs, `struct atmel_lcdc_dc_ops`, and `struct atmel_hlcdc_dc_desc`.
- Dependencies: `regmap`, DRM plane/core types, MFD `struct atmel_hlcdc` from the parent subsystem.
- Integration role: contract layer connecting the driver’s per-file logic and describing per-SoC register placement.
- Risks: many layout fields use `0` as “unsupported”, so consumers must guard every access; DMA descriptor order/alignment is hardware-defined and must not drift.
- Study notes: the ops table is the main HLCDC vs XLCDC abstraction point for scaler, buffer programming, IRQ debug, and atomic enable/disable behavior.
