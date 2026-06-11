# Research: sources/bpf-next/drivers/dma/stm32/stm32-mdma.c

Source group: `group-001272-d294f231dcad`
Grouped report: `Docs/researches/groups/group-001272-d294f231dcad_research.md`

## `sources/bpf-next/drivers/dma/stm32/stm32-mdma.c`
- Purpose: DMAengine driver for STM32 MDMA, supporting slave SG, cyclic, and memcpy transfers, with optional hardware-triggered memory-to-memory chaining from another STM32 DMA engine.
- Important symbols: register map macros for `CCR/CTCR/CBNDTR/CLAR/CTBR`; `stm32_mdma_chan_config` for DT/runtime channel policy; `stm32_mdma_hwdesc` as the hardware linked-list item; `stm32_mdma_desc` as the software wrapper over one or more HW descriptors; `stm32_mdma_dma_config` for STM32-DMA-to-MDMA trigger metadata.
- Core flow: `stm32_mdma_set_xfer_param()` derives widths, bursts, packing, bus selection, and request routing; `stm32_mdma_setup_hwdesc()` builds descriptor chains; `stm32_mdma_start_transfer()` programs channel registers from the first HW descriptor; the IRQ handler advances cyclic state, completes descriptors, and starts the next queued transfer via `virt-dma`.
- Dependencies/integration: relies on `virt-dma`, DMA pools for 64-byte aligned HW descriptors, runtime PM, reset/clock control, OF DMA translation (`stm32_mdma_of_xlate()`), and DT properties `dma-channels`, `dma-requests`, and `st,ahb-addr-masks`.
- Visible risks: `stm32_mdma_desc_residue()` adds pending bytes with `STM32_MDMA_CBNDTR_BNDT(hwdesc->cbndtr)` instead of a `_GET`-style decode, which looks like field re-encoding rather than extraction; `stm32_mdma_pm_suspend()` returns `-EBUSY` on active channels without balancing the earlier `pm_runtime_resume_and_get()`; `stm32_mdma_slave_config()` treats `peripheral_config` as `struct stm32_mdma_dma_config *` when `peripheral_size` is nonzero, with no visible structural validation.
- Study notes: this driver is a good example of Linux DMAengine “software descriptor + hardware LLI” composition, and of adapting burst/width policy dynamically from alignment, trigger mode, and bus topology.
