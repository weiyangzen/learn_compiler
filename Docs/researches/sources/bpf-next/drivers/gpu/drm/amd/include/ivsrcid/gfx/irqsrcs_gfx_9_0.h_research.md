# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_9_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_9_0.h`
- Purpose: baseline GFX9 interrupt source IDs for CP, RLC, GRBM, and SQ.
- Important symbols/configuration: macros for CP ring/IB interrupt packets, EOP, opcode/privilege/semaphore faults, context empty/busy, wait-reg timeout, GDS/ECC/FUE, `CP_COMPUTE_QUERY_STATUS`, `CP_VM_DOORBELL`, `RLC_STRM_PERF_MONITOR_INTERRUPT`, `GRBM_RD_TIMEOUT_ERROR`, `SQ_INTERRUPT_ID`.
- Dependencies/integration: one of the older generation maps likely used by shared interrupt code that selects the proper header per IP version.
- Risks: values are simple but semantically dense; many represent fault classes that require additional status-register reads not described here. This file does not define context IDs, only source IDs.
- Study notes: it forms the reference template for later GFX10/11/12 files, which mostly append or reinterpret events rather than renumber this classic CP block.
