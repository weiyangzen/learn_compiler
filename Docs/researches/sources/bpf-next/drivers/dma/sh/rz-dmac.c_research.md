# Research: sources/bpf-next/drivers/dma/sh/rz-dmac.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/rz-dmac.c`
- **Purpose:** DMAengine driver for Renesas RZ/G2L-family DMAC using `virt-dma` plus a hardware ring of link-mode descriptors (`rz_lmdesc`), supporting memcpy and slave SG.
- **Core structures:** `rz_dmac_desc` is a virtual descriptor carrying memcpy or SG metadata; `rz_dmac_chan` owns `ld_free/ld_queue/ld_active` software lists and a coherent `lmdesc` ring (`base/head/tail/base_dma`) used by hardware.
- **Descriptor model:** `rz_lmdesc_setup()` initializes a circular hardware list with `nxla` chaining. `rz_dmac_prepare_desc_for_memcpy()` emits one hardware descriptor; `rz_dmac_prepare_descs_for_slave_sg()` emits one per SG element and clears `CHCFG_DEM` on the last segment.
- **Channel execution:** `rz_dmac_issue_pending()` selects the first queued software descriptor, stores it in `channel->desc`, and `rz_dmac_xfer_desc()` translates it into hardware state before `rz_dmac_enable_hw()` programs `NXLA/CHCFG/CHCTRL`.
- **Configuration / DT:** `rz_dmac_chan_filter()` decodes one phandle argument into `mid_rid` plus CHCFG bits, so OF wiring directly affects request routing and channel mode. Some SoCs use ICU callbacks (`rzv2h_icu_register_dma_req`, `rzt2h_icu_register_dma_req`) instead of external DMARS registers.
- **IRQ / status:** hard IRQ clears END or reports `CHSTAT_ER`; threaded IRQ completes the active virtual descriptor, recycles it to `ld_free`, and immediately kicks the next queued request. Residue is derived from `CRLA/CRTB` and remaining link descriptors.
- **Integration role:** platform driver with reset control and runtime PM; probe deasserts reset, allocates a coherent 64-entry link descriptor ring per channel, registers the DMAengine device, then exposes DT DMA provider services.
- **Visible risks:** `rz_dmac_chan_get_residue()` uses `list_first_entry(&channel->ld_active, ...)` without an explicit `list_empty()` guard, which is fragile if residue is queried with no active descriptor. Error recovery is minimal on `CHSTAT_ER`. Probe error cleanup appears easy to get wrong because channel-local coherent allocations are freed manually.
- **Study notes:** the main concept is “software virt descriptor -> one or more hardware link descriptors.” Understand the difference between `channel->desc` (current software request) and the hardware `lmdesc` ring state.
