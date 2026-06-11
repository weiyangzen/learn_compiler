# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.c`
- Purpose: VF transmit-queue resource management and completion cleanup, not packet formatting/submission itself. It allocates IQ descriptor rings/SGL memory, tracks pending skbs, processes hardware completions, and frees pending DMA mappings on shutdown.
- Important symbols/flow: `octep_vf_setup_iq*`, `octep_vf_free_iq*`, `octep_vf_iq_process_completions`, `octep_vf_iq_free_pending`, `octep_vf_clean_iqs`. Completion handling distinguishes linear vs gather skb paths and updates queue/network wakeup state with `netif_subqueue_completed_wake`.
- Dependencies/integration/risk: depends on config macros for ring sizes and thresholds, `hw_ops.update_iq_read_idx/setup_iq_regs`, coherent DMA allocation for descriptors/SGLs, and per-descriptor metadata from `octep_vf_tx.h`. Risks: SG unmap indexing is format-sensitive; completion accounting must stay aligned with producer-side descriptor population from code not shown here.
