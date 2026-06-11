# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_printk.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_printk.h`
- Purpose: SR-IOV-aware logging wrappers that prepend `PF: ` or `VF: ` based on current virtualization mode.
- Important symbols/config: `xe_sriov_printk_prefix()`, level wrappers (`xe_sriov_err`, `xe_sriov_notice`, `xe_sriov_dbg`, etc.), and `xe_sriov_dbg_verbose()` gated by `CONFIG_DRM_XE_DEBUG_SRIOV`.
- Dependencies/integration/risk/study: Thin wrapper over `xe_printk.h`. Useful for reading logs from provisioning/service/migration code; the verbose path compiles to `typecheck()` when disabled, so callers remain type-checked without runtime output.
