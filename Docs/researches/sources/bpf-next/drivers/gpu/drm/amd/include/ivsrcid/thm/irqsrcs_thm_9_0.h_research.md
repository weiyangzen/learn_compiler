# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/thm/irqsrcs_thm_9_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/thm/irqsrcs_thm_9_0.h`
Purpose: thermal block interrupt source IDs for THM 9.0.

Important symbols: `THM_9_0__SRCID__THM_DIG_THERM_L2H` (`0`) and `THM_9_0__SRCID__THM_DIG_THERM_H2L` (`1`) represent thermal threshold crossings upward and downward.

Dependencies/integration: supports thermal interrupt handling where the driver needs to know whether ASIC temperature crossed above the high threshold or below the low threshold.

Risks/study notes: semantics depend on register programming of `CG_THERMAL_INT.*` thresholds elsewhere. The header only labels transition direction; it does not encode policy or units.
