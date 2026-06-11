# Research: sources/bpf-next/drivers/media/platform/ti/j721e-csi2rx/j721e-csi2rx.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/j721e-csi2rx/j721e-csi2rx.c`
- Purpose: V4L2/media-controller capture driver for the TI J721E CSI2RX shim. It binds to a CSI bridge subdevice, exposes one capture node, programs shim registers, and moves frames via DMAengine rather than bespoke ISR logic.
- Important symbols: format table `ti_csi2rx_formats`, shim setup (`ti_csi2rx_setup_shim`), DMA state machine (`struct ti_csi2rx_dma`, `ti_csi2rx_start_dma`, `ti_csi2rx_dma_callback`, `ti_csi2rx_stop_dma`, `ti_csi2rx_drain_dma`), vb2 ops, link validation, async notifier callbacks, and probe/remove helpers.
- Dependencies: DMAengine, Cadence CSI2RX bridge API (`cdns_csi2rx_negotiate_ppc`), media-controller graph APIs, vb2 DMA-contig, V4L2 async notifier, OF child-platform population, and MIPI CSI-2 data-type constants.
- Integration role: acts as the sink video node behind a separate CSI bridge subdevice. It validates upstream pad formats, negotiates pixels-per-clock, configures shim unpacking/packing, and DMA-transfers incoming PSI-L traffic into queued buffers.
- Risks: format support is limited to the static table and intentionally omits many potentially valid formats; restart-after-drop path depends on draining stale PSI-L data and warns partial frames may still occur; `s_stream` errors from the source abort after DMA setup; width is rounded down to PSI-L word boundaries, which may surprise userspace.
- Study notes: this driver is simpler than CAL/VPIF structurally: no custom interrupt handler, one video node, DMAengine completion callbacks instead of per-frame register IRQ decoding.
