# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_submit.h`
- Purpose: submission/resource-management API for PXP control traffic.
- Important symbols: alloc/free of execution resources and three session control submit functions.
- Integration role: used by `xe_pxp.c`; keeps firmware/batch logic separated from the state machine.
