# Research: sources/bpf-next/drivers/dma/at_xdmac.c

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

## `sources/bpf-next/drivers/dma/at_xdmac.c`
- Purpose: newer Atmel/Microchip XDMAC driver with richer linked-list descriptors, slave/cyclic/interleaved/memcpy/memset support, tasklet-based completion, and runtime/system PM integration.
- Important symbols:
  - SoC abstraction: `struct at_xdmac_layout` captures register-layout and feature differences (`sdif`, `axi_config`).
  - Descriptor model: `struct at_xdmac_desc` embeds hardware LLD, dmaengine descriptor, transfer list linkage, and `active_xfer` state.
  - Submission/execution: `at_xdmac_tx_submit()`, `at_xdmac_start_xfer()`, `at_xdmac_advance_work()`.
  - Prep builders: `at_xdmac_prep_slave_sg()`, `at_xdmac_prep_dma_cyclic()`, `at_xdmac_prep_interleaved()`, `at_xdmac_prep_dma_memcpy()`, `at_xdmac_prep_dma_memset()`, `at_xdmac_prep_dma_memset_sg()`.
  - Completion/error path: `at_xdmac_interrupt()` stores per-channel IRQ state, `at_xdmac_tasklet()` completes or reports errors.
  - Status/PM: `at_xdmac_tx_status()` computes residue from `CNDA/CUBC/CC`, while suspend/resume paths preserve cyclic channels and runtime PM references.
- Dependencies: DMA pools, OF DMA, AT91 XDMAC DT argument macros, clock + runtime PM, tasklets, platform IRQ, layout match data.
- Integration role: registers an OF DMA controller for multiple compatible SoCs and exposes broad DMAengine capabilities including `DMA_PRIVATE`.
- Risks:
  - Runtime PM reference management is distributed across start, pause, terminate, suspend, and active-descriptor helpers; correctness is subtle.
  - `tx_status()` assumes the active transfer list is populated and performs multi-register residue reconstruction with retry heuristics.
  - Failure paths frequently splice descriptor lists back into the free list; list integrity is important for recovery.
  - Cyclic state is tracked with separate user/internal pause bits, increasing state-machine complexity.
- Study notes: the driver’s core idea is a reusable DMA-pool-backed descriptor graph plus per-layout register handling; descriptor “view” selection (`NDV1/2/3`) determines which hardware fields reload from memory.
