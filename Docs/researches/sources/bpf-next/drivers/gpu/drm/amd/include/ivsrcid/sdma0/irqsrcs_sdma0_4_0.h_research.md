# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma0/irqsrcs_sdma0_4_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma0/irqsrcs_sdma0_4_0.h`
- Purpose: SDMA0 4.0 interrupt source IDs for DMA faults, traps, preemption, and queue-state events.
- Important symbols/configuration: atomic return/timeout (`217/218`), `SDMA_IB_PREEMPT`, `SDMA_ECC`, page fault/null/XNACK, `SDMA_TRAP`, semaphore timeout pair, `SDMA_SRAM_ECC`, `SDMA_PREEMPT`, `SDMA_VM_HOLE`, `SDMA_CTXEMPTY`, `SDMA_DOORBELL_INVALID`, `SDMA_FROZEN`, `SDMA_POLL_TIMEOUT`, `SDMA_SRBMWRITE`.
- Dependencies/integration: intended for the first SDMA engine’s interrupt decode path; source values align with the older unified VI/GFX-domain numbering scheme rather than the newer low-number GFX11+ SDMA IDs.
- Risks: formatting is inconsistent, but numeric content is the real contract. `SDMA_XNACK` comment explains it is a retry timeout, which later generations rename more explicitly as page timeout.
- Study notes: this file pairs naturally with `sdma1_4_0`; only the macro prefix changes, which implies identical source ID semantics across SDMA engines.
