# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_1_0.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/gfx/irqsrcs_gfx_12_1_0.h`
- Purpose: refined GFX12.1.0 interrupt map with more explicit event separation and additional SDMA/CP poison-management events.
- Important symbols/configuration: splits `UTCL2_FAULT`, `UTCL2_RETRY`, `UTCL2_DATA_POISONING`; adds `SDMA_INVALID_ADDR`, `SDMA_INVALID_RB_PTR`, `SDMA_BE_EXCEPTION`; restores explicit `CP_RB_INT_PKT`, `CP_IB1_INT_PKT`, `CP_IB2_INT_PKT`, `CP_DMA_WATCH_INTERRUPT`; adds `CP_SUSPEAND_REQ_INTERRUPT`, `CP_RESUME_REQ_INTERRUPT`, `RLC_POISON_INTERRUPT`, `PMR_EA_ERROR_INTERRUPT`.
- Dependencies/integration: newer-generation interrupt decode table for driver code that needs finer-grained error reporting and suspend/resume event handling. Some IDs intentionally alias (`CP_SUSPEAND_REQ_INTERRUPT` and `RLC_STRM_PERF_MONITOR_INTERRUPT` both at `202`; likewise `203`) but comments explain context-driven interpretation.
- Risks: aliasing is heavier here than prior files; disambiguation depends on engine/context outside the macro name space. There is also a spelling bug in `CP_SUSPEAND_REQ_INTERRUPT`, which consumers must preserve if referencing the macro literally.
- Study notes: this is the richest single-file example of interrupt taxonomy growth. The comments around `RLC_STRM_PERF_MONITOR_INTERRUPT` are useful because they document how `ContextID` bits carry poison VMID/reset information.
