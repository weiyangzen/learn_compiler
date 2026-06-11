# Research: sources/bpf-next/drivers/dma/xilinx/xdma.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/xilinx/xdma.c`
Platform DMAengine driver for AMD/Xilinx XDMA, using `virt-dma`, regmap MMIO, per-channel descriptor-block pools, and support for slave SG, cyclic, and interleaved transfers.

- Purpose: wraps XDMA H2C and C2H channels into a single `dma_device`, plus exports helper APIs to map/enable/disable user interrupts.
- Important symbols/configuration: `struct xdma_device`, `struct xdma_chan`, `struct xdma_desc`, `struct xdma_desc_block`; channel detection in `xdma_alloc_channels()`, descriptor allocation in `xdma_alloc_desc()`, start/stop via `xdma_xfer_start()` / `xdma_xfer_stop()`.
- Descriptor model: software descriptors own one or more DMA-pool-allocated descriptor blocks, each holding `XDMA_DESC_ADJACENT` hardware descriptors; SG transfers chain blocks with `xdma_link_sg_desc_blocks()`, cyclic transfers loop within one block via `xdma_link_cyclic_desc_blocks()`.
- Supported transfer modes: slave SG (`xdma_prep_device_sg()`), cyclic (`xdma_prep_dma_cyclic()`), and interleaved (`xdma_prep_interleaved_dma()`); channel direction is enforced against `xdma_chan->dir`.
- Completion path: `xdma_channel_isr()` reads clear-on-read status, checks errors, consumes `XDMA_CHAN_COMPLETED_DESC`, updates `completed_desc_num`, handles cyclic/interleaved repeat semantics, completes descriptors via `vchan_cookie_complete()` or `vchan_cyclic_callback()`, and restarts partial multi-block transfers.
- Dependencies/integration: relies on `virt-dma`, `regmap`, DMA pools, platform data (`struct xdma_platdata`, device map/filtering), and a PCI parent device for descriptor DMA allocations.
- Risks: `xdma_issue_pending()` ignores the return code from `xdma_xfer_start()`; `xdma_terminate_all()` marks the current descriptor complete before termination bookkeeping, which may blur stop vs success semantics; cyclic prep hard-limits period count to `XDMA_DESC_ADJACENT` and period size to `XDMA_DESC_BLEN_MAX`.
- Study notes: the driver has one `dma_device` spanning both H2C and C2H channels, filtered by `xdma_filter_fn()`; user IRQ helpers are separate from DMA request handling and operate on the same hardware interrupt vector space.
