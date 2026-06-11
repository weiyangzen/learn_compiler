# Research: sources/bpf-next/drivers/dma/uniphier-xdmac.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/uniphier-xdmac.c`
UniPhier external DMA controller driver supporting memcpy and slave SG through `virt-dma`, with DT-based channel/request-factor binding and node-based transfer splitting.

- Purpose: exposes up to 16 external DMA channels for MEM<->DEV and MEM<->MEM operations.
- Important symbols/configuration: `struct uniphier_xdmac_desc_node` and flexible-array `struct uniphier_xdmac_desc`; register fields like `XDMAC_TFA`, `XDMAC_SADM/DADM`, `XDMAC_ITS`, `XDMAC_TNUM`; `XDMAC_MAX_WORDS` and `XDMAC_MAX_WORD_SIZE` bound transfers.
- Execution model: `uniphier_xdmac_prep_dma_memcpy()` and `uniphier_xdmac_prep_slave_sg()` precompute a list of transfer nodes with source/destination addresses, burst size, and burst count; `uniphier_xdmac_chan_start()` programs one node at a time.
- Configuration path: `uniphier_xdmac_slave_config()` stores `dma_slave_config`; OF DMA translation (`of_dma_uniphier_xlate`) assigns `chan_id` and per-channel `req_factor` from phandle args.
- Completion/error handling: a single shared IRQ iterates all channels; per-channel handler advances `cur_node`, completes descriptors with `vchan_cookie_complete()`, or logs and stops on error.
- Dependencies/integration: uses `virt-dma`, OF DMA controller registration, and Linux bitfield helpers (`FIELD_PREP`) to encode bus widths and request timing.
- Risks: slave SG rejects any segment whose length is not an integer multiple of `maxburst * buswidth`; memcpy descriptor splitting computes `nr = 1 + len / XDMAC_MAX_WORD_SIZE`, which can over-allocate one node for exact multiples; `device_tx_status` is just `dma_cookie_status`, so there is no residue computation.
- Study notes: this driver treats MEM-side width as forced 8-byte for many cases and only the device side honors configured buswidth; channel phandle args are semantically important because they supply hardware request pacing.
