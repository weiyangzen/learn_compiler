# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_debugfs.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pxp_debugfs.c`
- Purpose: debugfs visibility/control for PXP.
- Important symbols: `pxp_info()` prints state/key instance; `pxp_terminate()` simulates a termination interrupt; `xe_pxp_debugfs_register()` installs `pxp/info` and `pxp/terminate`.
- Dependencies/integration: reaches into `xe_pxp` state under `pxp->mutex`, and reuses `xe_pxp_irq_handler()` instead of open-coding termination.
- Risks: `pxp_terminate()` reads `pxp->status` without locking after readiness check; likely acceptable for debugfs but worth noting. Debugfs behavior depends on primary minor/debugfs root existing.
