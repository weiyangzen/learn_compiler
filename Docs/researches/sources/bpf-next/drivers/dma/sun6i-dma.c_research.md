# Research: sources/bpf-next/drivers/dma/sun6i-dma.c

Source group: `group-001272-d294f231dcad`
Grouped report: `Docs/researches/groups/group-001272-d294f231dcad_research.md`

## `sources/bpf-next/drivers/dma/sun6i-dma.c`
- Purpose: DMAengine driver for newer Allwinner DMA controllers with real hardware linked-list items (LLIs), plus a software allocator that multiplexes more virtual channels/endpoints onto fewer physical channels.
- Important symbols: `sun6i_dma_config` carries SoC-specific burst/DRQ/mode encoding and capability flags; `sun6i_dma_lli` is the hardware descriptor; `sun6i_desc` owns an LLI chain; `sun6i_pchan` is a physical engine channel; `sun6i_vchan` is the DMAengine-facing queue.
- Core flow: prep functions allocate LLI chains from a DMA pool; `sun6i_dma_issue_pending()` queues vchans onto `sdev->pending`; `sun6i_dma_tasklet()` assigns free physical channels and starts descriptors; the IRQ handler completes non-cyclic work or reissues cyclic callbacks and lets the tasklet refill hardware.
- Dependencies/integration: tied to `virt-dma`, tasklets, DMA pools constrained to `GFP_DMA32` for link-address compatibility, OF DMA translation by request port, clock/reset control, and SoC match tables for A31/A23/A83T/H3/V3s/A64/A100/H6 variants.
- Visible risks: `sun6i_dma_interrupt()` indexes `pchan = sdev->pchans + j` for every IRQ bank, ignoring the outer bank offset, so channels above 7 appear misdecoded; `sun6i_dma_tx_status()` computes `txd = to_sun6i_desc(&vd->tx)` before checking whether `vd` is NULL; `sun6i_dma_prep_dma_cyclic()` does not visibly validate `period_len` or require `buf_len % period_len == 0`, so zero or ragged periods can misbehave.
- Study notes: compared with `sun4i-dma.c`, this file shows the transition from software-SG emulation to hardware LLI usage, while still keeping software ownership of pchan scheduling and fairness.
