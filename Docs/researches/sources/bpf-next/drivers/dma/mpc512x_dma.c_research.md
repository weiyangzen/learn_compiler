# Research: sources/bpf-next/drivers/dma/mpc512x_dma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mpc512x_dma.c`
- Purpose: Freescale MPC512x/MPC8308 DMA engine driver supporting memcpy plus limited slave SG transfers through software-managed Transfer Control Descriptors (TCDs).
- Important symbols: `struct mpc_dma_tcd` mirrors hardware TCD layout; each channel owns `free/prepared/queued/active/completed` descriptor lists and cached peripheral settings; `mpc_dma_execute()` coalesces queued descriptors into one hardware chain by programming `dlast_sga/e_sg/start`; IRQs move `active` to `completed`, and a tasklet runs callbacks and returns descriptors to `free`.
- Dependencies/integration: supports 64-channel MPC512x and 16-channel MPC8308 variants, different start semantics for software-triggered versus request-line-driven transfers, OF registration via `of_dma_xlate_by_chan_id`, and coherent TCD storage per channel.
- Risks/study notes: slave SG is intentionally restricted to `sg_len == 1`; `mpc_dma_prep_slave_sg()` uses `list_first_entry(&mchan->free, ...)` without an emptiness check, which is unsafe on an empty free list; the header comment’s alignment/maxburst restrictions are enforced in pieces across config and prep code, so this file is worth reading together with its top-of-file limitations block.
