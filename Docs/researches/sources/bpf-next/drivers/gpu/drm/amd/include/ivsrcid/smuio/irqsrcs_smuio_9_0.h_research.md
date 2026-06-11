# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/smuio/irqsrcs_smuio_9_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/smuio/irqsrcs_smuio_9_0.h`
Purpose: declares SMUIO 9.0 interrupt source IDs.

Important symbols: only `SMUIO_9_0__SRCID__SMUIO_GPIO19` is defined, mapped to source ID `83`.

Dependencies/integration: likely used by GPIO-related interrupt routing inside AMDGPU/SMU integration. The narrow scope implies only one relevant exposed interrupt for this block/version in the visible subset.

Risks/study notes: extremely minimal table, so consumers must not assume a broader enumeration exists. If newer ASIC revisions add more SMUIO interrupts, this header shape will not scale without churn.
