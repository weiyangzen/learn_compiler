# Research: sources/bpf-next/drivers/dma/sh/rcar-dmac.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/rcar-dmac.c`
- **Purpose:** DMAengine driver for Renesas R-Car Gen2/Gen3/Gen4 DMAC, supporting `DMA_MEMCPY`, slave SG, and cyclic transfers with either per-chunk programming or hardware descriptor lists.
- **Core structures:** `rcar_dmac_desc` is the software transaction object; it owns a list of `rcar_dmac_xfer_chunk` entries and optional coherent `rcar_dmac_hw_desc` memory. `rcar_dmac_chan` tracks descriptor state in `free/pending/active/done/wait` lists plus a `running` descriptor.
- **Important flow:** `rcar_dmac_chan_prep_sg()` splits SG entries into hardware-sized chunks, handles 4 GiB boundary splitting on 64-bit DMA, decides whether `hwdescs.use` is allowed, and fills coherent descriptor memory via `rcar_dmac_fill_hwdesc()`. `rcar_dmac_issue_pending()` moves pending work to active and calls `rcar_dmac_chan_start_xfer()`.
- **Hardware programming:** `rcar_dmac_chan_start_xfer()` has two distinct modes. Non-descriptor mode writes `SAR/DAR/TCR` for the current chunk. Descriptor mode writes `DMADPBASE`, `DMACHCRB`, repeat bits, and interrupt mode; it also contains an explicit IOMMU erratum workaround that manually initializes `DMADAR`.
- **IRQ / completion:** hard IRQ clears channel status and advances either descriptor-stage or transfer-end state; the threaded IRQ invokes callbacks and recycles done descriptors into the `wait` list until acked. Residue is computed in `rcar_dmac_chan_get_residue()` from `CHCRB/TCRB` plus queued chunk sizes.
- **Integration role:** registered as a platform DMA provider through `of_dma_controller_register()`. `rcar_dmac_of_xlate()` allocates slave channels from DT and assigns `mid_rid`. Runtime PM resume reinitializes the controller with `rcar_dmac_init()`.
- **Visible risks:** descriptor/list lifetime is subtle and lock-heavy; `device_terminate_all()` explicitly notes a FIXME because the IRQ thread may still be running; hardware-descriptor mode is disabled when chunks cross 4 GiB regions; IOMMU-mapped devices forcibly mask channel 0 due to a documented corruption workaround.
- **Study notes:** follow the descriptor-state transitions first, then compare cyclic behavior in descriptor vs non-descriptor mode. The driver’s correctness hinges on `xfer_shift`, boundary splitting, and the separation between hard IRQ bookkeeping and threaded callback delivery.
