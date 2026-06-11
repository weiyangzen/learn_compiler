# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_10_1.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_10_1.h`
- Purpose: GFX10.1 interrupt source ID map for command processor and graphics core fault/status events.
- Important symbols/configuration: macros for `CP_RB_INTERRUPT_PKT`, `CP_GENERIC_INT`, `CP_IB1_INTERRUPT_PKT`, `CP_IB2_INTERRUPT_PKT`, `CP_EOP_INTERRUPT`, privilege faults, semaphore faults, `CP_COMPUTE_QUERY_STATUS`, `CP_VM_DOORBELL`, `RLC_STRM_PERF_MONITOR_INTERRUPT`, `GRBM_RD_TIMEOUT_ERROR`, `SQ_INTERRUPT_ID`.
- Dependencies/integration: used by gfx interrupt decode paths that translate IH ring source IDs into driver events for scheduler, fault handling, and diagnostics.
- Risks: `CP_GENERIC_INT` and `CP_IB1_INTERRUPT_PKT` both use source ID `177`, so context or packet origin outside this header must disambiguate. Coverage is intentionally partial: only selected GFX-domain events are named.
- Study notes: compared with GFX9, this file mostly preserves the CP/GRBM/SQ numbering, which helps explain cross-generation interrupt compatibility.
