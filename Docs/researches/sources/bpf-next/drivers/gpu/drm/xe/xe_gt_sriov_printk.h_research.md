# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_printk.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_printk.h`
- Purpose: GT-scoped SR-IOV logging macros layering GT and tile context into xe SR-IOV printk helpers.
- Important symbols: `xe_gt_sriov_err/notice/info/dbg`, plus `xe_gt_sriov_dbg_verbose` gated by `CONFIG_DRM_XE_DEBUG_SRIOV`.
- Dependencies/integration: used broadly by PF/VF SR-IOV modules for uniform log prefixes.
- Risks/study notes: in non-debug builds, verbose macro typechecks and compiles out.
