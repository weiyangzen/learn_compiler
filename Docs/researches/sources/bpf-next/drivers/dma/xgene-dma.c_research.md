# Research: sources/bpf-next/drivers/dma/xgene-dma.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/xgene-dma.c`
Large platform DMAengine driver for APM X-Gene SoC DMA, centered on hardware TX/RX descriptor rings, XOR/PQ offload, and per-channel software descriptor queues.

- Purpose: exposes up to four hardware channels, primarily for RAID-style XOR/PQ offload, backed by a ring manager and two rings per channel.
- Important symbols/configuration: extensive register/ring macros; core structs `xgene_dma`, `xgene_dma_chan`, `xgene_dma_ring`, `xgene_dma_desc_sw`; capability gating via `is_pq_enabled()` and channel IDs `XGENE_DMA_XOR_CHANNEL` / `XGENE_DMA_PQ_CHANNEL`.
- Descriptor/ring model: software descriptors contain up to two 32-byte hardware descriptors (`desc1`, `desc2`) to support 64-byte hardware commands; TX requests are copied into a DMA-owned TX ring, while completions are consumed from a CPU-owned RX ring.
- Execution path: `xgene_dma_prep_xor()` / `xgene_dma_prep_pq()` build chains of software descriptors in `tx_list`; `xgene_dma_tx_submit()` splices them onto `ld_pending`; `xgene_chan_xfer_ld_pending()` pushes them into the TX ring subject to `max_outstanding`.
- Completion/error handling: per-channel RX IRQ disables the IRQ and schedules a tasklet; `xgene_dma_cleanup_descriptors()` polls RX ring entries, logs descriptor-level errors, updates pending counts, runs callbacks/dependencies, and frees or defers descriptors based on ACK state.
- Dependencies/integration: uses `dma_pool` for software descriptors, coherent allocations for ring memory, multiple MMIO regions, clock/ACPI/OF support, and one `dma_device` per hardware channel.
- Risks: error signaling is mostly log-based rather than surfaced as DMAengine failure status; queue management is custom and separate from `virt-dma`; ring/descriptor setup is highly hardware-specific and depends on exact empty-signature protocol in RX descriptors.
- Study notes: start from ring creation (`xgene_dma_create_chan_rings()`), then follow `ld_pending` -> TX ring -> RX ring -> cleanup/tasklet; the driver’s meaningful functionality is XOR/PQ, not generic memcpy/slave DMA.
