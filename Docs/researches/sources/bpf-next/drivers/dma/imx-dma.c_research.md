# Research: sources/bpf-next/drivers/dma/imx-dma.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/imx-dma.c`
Purpose: dmaengine driver for legacy Freescale i.MX1/21/27 DMA hardware, with support for memcpy, slave SG, cyclic, and interleaved/2D transfers.

Important symbols/configuration:
- Register map/macros for the IMX DMA block and channel control bits (`DMA_*`, `CCR_*`, `DCR_*`).
- `imxdma_desc` tracks queued operations and transfer type; `imxdma_channel` manages software queues and channel state; `imxdma_engine` is the controller.
- Transfer prep functions: `imxdma_prep_slave_sg()`, `imxdma_prep_dma_cyclic()`, `imxdma_prep_dma_memcpy()`, `imxdma_prep_dma_interleaved()`.
- Execution/completion pipeline: `imxdma_xfer_desc()`, `imxdma_issue_pending()`, `dma_irq_handler()`, `dma_irq_handle_channel()`, `imxdma_tasklet()`.
- Error/watchdog support: `imxdma_err_handler()`, `imxdma_watchdog()`.

Dependencies:
- Uses classic dmaengine, not `virt-dma`; it manages `ld_free`, `ld_queue`, `ld_active` lists manually.
- OF integration via `imxdma_xlate()`, `of_dma_controller_register()`.
- Requires `struct imx_dma_data` from `<linux/dma/imx-dma.h>` for request line / peripheral setup.

Integration role:
- Adapts older fixed-function DMA hardware into modern dmaengine semantics, including SG emulation and 2D slot sharing.
- Platform probe wires per-channel IRQs differently for IMX1 vs IMX27-family hardware.

Risks:
- Descriptor pool is fixed (`IMXDMA_MAX_CHAN_DESCRIPTORS`); resource exhaustion yields `NULL` preps rather than backpressure.
- Cyclic transfers are implemented with chained SG structures pointing back to themselves; teardown/callback timing must remain exact.
- 2D slot management is global and reference-counted; bugs here would cross-impact channels.
- Error handling is split between IRQ and tasklet paths, making state recovery nontrivial.

Study notes:
- `imxdma_hw_chain()` is the key capability split between IMX27 and older hardware.
- This driver predates widespread `virt-dma` adoption, so queue/state code is more manual than newer DMA drivers.
