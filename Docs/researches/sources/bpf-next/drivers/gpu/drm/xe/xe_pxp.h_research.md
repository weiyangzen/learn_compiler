# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp.h`
- Purpose: public PXP driver interface.
- Important symbols: support/readiness queries, init/IRQ hooks, PM hooks, exec-queue registration, and BO/GEM key validation helpers.
- Integration role: thin contract consumed by queue management, query ioctl, debugfs, and display/BO validation paths.
- Risks/study notes: interface assumes `struct xe_pxp *` may be `NULL` when disabled; many callers rely on that convention.
