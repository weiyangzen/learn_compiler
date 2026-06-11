# Research: sources/bpf-next/drivers/dma/mmp_pdma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mmp_pdma.c`
- Purpose: Marvell/Spacemit peripheral DMA driver supporting memcpy, slave SG, and cyclic modes, with an ops table abstracting 32-bit versus 64-bit/LPAE descriptor formats.
- Important symbols: `struct mmp_pdma_ops` centralizes register and descriptor address access; channels maintain `chain_pending`, `chain_running`, optional `cyclic_first`, a per-channel descriptor pool, and an optional bound physical channel `phy`; `start_pending_queue()` binds a free hardware channel and programs the first descriptor address; `mmp_pdma_residue()` walks running descriptors against live hardware addresses.
- Dependencies/integration: uses platform data or DT for channel count, optional shared-versus-per-channel IRQ topology, OF DMA xlate via request-line argument (`drcmr`), clock/reset helpers, and `dma_pool`-allocated software/hardware descriptors.
- Risks/study notes: `mmp_pdma_prep_slave_sg()` uses `avail = sg_dma_len(sgl)` inside the SG loop instead of `sg_dma_len(sg)`, which is a visible bug for multi-entry SG lists; some slave-prep paths write `desc.dsadr/dtadr` directly instead of going through 64-bit ops helpers; terminate/free logic is list-centric and relies on callers not racing active hardware after `disable_chan()`.
