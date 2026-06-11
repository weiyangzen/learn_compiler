# Research: sources/bpf-next/drivers/dma/sprd-dma.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sprd-dma.c`
- **Purpose:** Spreadtrum DMA driver using `virt-dma`, supporting memcpy, slave SG, optional hardware link-lists, two-stage channel choreography, request-ID routing, pause/resume, and runtime clock management.
- **Core structures:** `sprd_dma_chn_hw` is a full software image of channel registers; each `sprd_dma_desc` contains one such image plus direction and `virt_dma_desc`. `sprd_dma_chn` adds slave config, link-list metadata, current descriptor, device/request IDs, and mode fields.
- **Preparation path:** `sprd_dma_prep_dma_memcpy()` synthesizes a single register image from alignment/length. `sprd_dma_prep_slave_sg()` optionally fills a caller-provided hardware link-list (`context`), decodes channel/trigger/interrupt mode from `flags`, and prepares the first runtime descriptor image via `sprd_dma_fill_desc()`.
- **Execution path:** `sprd_dma_issue_pending()` starts a queued descriptor if idle. `sprd_dma_start()` copies the descriptor’s register image into hardware, programs UID/pending bits, optionally sets global two-stage configuration, enables the channel, and may emit a software request.
- **IRQ / completion:** the global IRQ handler scans active interrupt bits, reads the per-channel interrupt cause, clears it, emits cyclic callbacks for link-list cyclic use, or completes the current descriptor and starts the next one when transfer completion is inferred by `sprd_dma_check_trans_done()`.
- **Integration role:** variable-sized device allocation based on DT `dma-channels`/`#dma-channels`; optional IRQ; runtime PM gates one required clock and one optional clock; OF DMA registration uses `of_dma_simple_xlate` with a custom filter that stores `dev_id`.
- **Visible risks:** residue reporting in `sprd_dma_tx_status()` is rough; for queued descriptors it returns configured transfer lengths, and for running descriptors it returns a raw address-like progress value rather than an obvious “bytes remaining” computation. The filter function always succeeds and simply writes `dev_id`, so exclusivity/policy is external. Mode bits packed into `flags` are powerful but under-validated.
- **Study notes:** the best mental model is “descriptor equals register snapshot.” The unusual parts are the two-stage global register programming and caller-supplied link-list memory for cyclic or multi-SG hardware chaining.
