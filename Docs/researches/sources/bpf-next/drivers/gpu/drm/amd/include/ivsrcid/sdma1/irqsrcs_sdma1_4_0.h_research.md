# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_4_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_4_0.h`
- Purpose: SDMA1 4.0 interrupt source IDs for the second SDMA engine.
- Important symbols/configuration: numerically identical to `sdma0_4_0` for atomic completion/timeouts, IB preempt, ECC/page faults/XNACK, trap, semaphore failures, SRAM ECC, preempt, VM hole, context empty, invalid doorbell, frozen, poll timeout, and SRBM write protection.
- Dependencies/integration: consumed by SDMA1-specific interrupt handling; the distinct prefix lets shared code bind the same event meaning to different engine instances.
- Risks: because IDs match SDMA0, engine identity must come from interrupt client/source routing outside this header. Copy-paste formatting issues mirror the SDMA0 4.0 file, reinforcing that these are likely generated.
- Study notes: if studying multi-engine SDMA support, compare this with `sdma0_4_0` to confirm that engine differentiation is external to source ID numbering.
