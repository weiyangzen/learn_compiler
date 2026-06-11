# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vce/irqsrcs_vce_4_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vce/irqsrcs_vce_4_0.h`
Purpose: defines VCE 4.0 trap context IDs, not source IDs.

Important symbols: `VCE_4_0__CTXID__VCE_TRAP_GENERAL_PURPOSE`, `...LOW_LATENCY`, `...REAL_TIME` map to context IDs `0`, `1`, `2`.

Dependencies/integration: likely used to interpret VCE trap/context payloads after an interrupt rather than to identify the interrupt source itself.

Risks/study notes: naming is materially different from the other headers: `CTXID` instead of `SRCID`. A reader or generic include path could easily misuse it as a source-ID table.
