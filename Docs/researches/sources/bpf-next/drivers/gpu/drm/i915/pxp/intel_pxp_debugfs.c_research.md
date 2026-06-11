# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.c`
- Purpose: exposes basic PXP state and a manual termination trigger in debugfs.
- Important symbols: `pxp_info_show()`, `pxp_terminate_set()`, and `intel_pxp_debugfs_register()`.
- Dependencies/integration: depends on debugfs, `intel_pxp_irq_handler()`, completion wait, and GT IRQ lock.
- Risks/study notes: `terminate_state` simulates a termination interrupt rather than directly calling teardown logic, so it exercises session work/IRQ flow. It only works when PXP is already active.
