# Research: sources/bpf-next/drivers/dma/stm32/stm32-dmamux.c

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/stm32/stm32-dmamux.c`
- Purpose: DMA router driver for STM32 DMAMUX, mapping abstract request lines onto downstream DMA master channels.
- Important symbols: `stm32_dmamux`, `stm32_dmamux_data`, `stm32_dmamux_route_allocate()`, `stm32_dmamux_free()`, the `dma_inuse` bitmap, and CCR backup array for suspend/resume.
- Dependencies: OF DMA router support, runtime PM, clk/reset, and downstream DMA masters referenced through the `"dma-masters"` property.
- Integration role: allocates a free DMAMUX output, rewrites the caller’s DMA specifier into the downstream master’s expected 4-cell form, programs `STM32_DMAMUX_CCR(chan)`, and releases mappings through `route_free`.
- Risks: channel space is capped at 32 outputs; supported master compatibility matching is hardcoded to `"st,stm32-dma"`; route allocation mutates `dma_spec` in place and relies on correct phandle/node lifetime handling; suspend/resume restores raw CCR state only.
- Study notes: the router’s main job is spec translation plus channel accounting; `dma_reqs[]` stores per-master capacity so a flat DMAMUX channel index can be mapped back to the correct master and local channel number.
