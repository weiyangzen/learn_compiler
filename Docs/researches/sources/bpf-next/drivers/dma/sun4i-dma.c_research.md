# Research: sources/bpf-next/drivers/dma/sun4i-dma.c

Source group: `group-001272-d294f231dcad`
Grouped report: `Docs/researches/groups/group-001272-d294f231dcad_research.md`

## `sources/bpf-next/drivers/dma/sun4i-dma.c`
- Purpose: DMAengine driver for older Allwinner controllers that split hardware into “normal” DMA and “dedicated” DMA blocks; SG and cyclic behavior are implemented in software because the hardware lacks linked-list execution.
- Important symbols: `sun4i_dma_config` captures SoC-specific encoding differences; `sun4i_dma_pchan` is a physical hardware channel; `sun4i_dma_vchan` is the client-facing virtual channel; `sun4i_dma_promise` models one hardware transfer; `sun4i_dma_contract` groups promises into a DMAengine descriptor.
- Core flow: prep paths build contracts from promises (`generate_ndma_promise()`, `generate_ddma_promise()`), `__execute_vchan_pending()` binds a free physical channel and programs one promise, and the IRQ handler retires promises, handles cyclic callbacks, frees pchans, and opportunistically schedules more work.
- Dependencies/integration: uses `virt-dma`, a pchan usage bitmap, OF DMA translation with two-cell endpoint selection (`is_dedicated`, `endpoint`), optional reset control for Suniv, and SoC tables that swap register encodings and limits.
- Visible risks: `sun4i_dma_of_xlate()` validates endpoints against the generic `SUN4I_*_DRQ_TYPE_LIMIT` constants instead of the matched SoC config, so smaller Suniv endpoint spaces can be overaccepted; `sun4i_dma_prep_dma_cyclic()` and `sun4i_dma_prep_slave_sg()` have explicit TODO-style early returns that leak already allocated promises/contracts on partial failure; dedicated-DMA timing is hard-coded to `SUN4I_DDMA_MAGIC_SPI_PARAMETERS`, so correctness for non-SPI-style peripherals depends on undocumented hardware behavior.
- Study notes: the “contract/promise” abstraction is the key design idea here; it replaces hardware LLIs with software sequencing and makes the interrupt path the real scheduler.
