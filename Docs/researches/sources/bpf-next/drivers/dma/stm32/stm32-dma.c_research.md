# Research: sources/bpf-next/drivers/dma/stm32/stm32-dma.c

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/stm32/stm32-dma.c`
- Purpose: DMAengine driver for the older STM32 DMA controller with up to 8 streams, supporting slave SG, cyclic, and optional memcpy mode.
- Important symbols: `stm32_dma_cfg`, `stm32_dma_chan_reg`, `stm32_dma_desc`, `stm32_dma_chan`, `stm32_dma_device`; register helpers; transfer tuners such as `stm32_dma_set_xfer_param()`, burst/FIFO helpers, and pause/resume support.
- Core flow: OF translation via `stm32_dma_of_xlate()` picks a stream config, `stm32_dma_slave_config()` stores runtime config, prep functions build `stm32_dma_desc` SG snapshots, `stm32_dma_start_transfer()` programs hardware, and `stm32_dma_chan_irq()` advances/completes transfers.
- Dependencies: `virt-dma`, per-stream IRQs, runtime PM, clocks/resets, OF DMA controller registration, and an optional `st,mem2mem` DT property.
- Integration role: registers a DMAengine controller/provider for STM32 SoCs, and optionally exposes memcpy in addition to slave/cyclic paths.
- Risks: cyclic and double-buffer pause/resume logic is subtle and temporarily disables `CIRC`/`DBM`; residue computation explicitly acknowledges races with hardware CT switching; FIFO/burst heuristics depend on alignment and threshold choices; MDMA trigger support overloads `dma_slave_config.peripheral_size` / `peripheral_config`.
- Study notes: `chan_reg` is a software shadow/template for hardware registers per SG element; descriptor execution is single-active-desc plus queued `virt-dma`; compare non-cyclic SG progression with cyclic double-buffer progression.
