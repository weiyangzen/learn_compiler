# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_debugfs.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_debugfs.c`
Purpose: wires GuC-specific debugfs files under the GT `uc` directory. Important symbols: `guc_debugfs_show()` (generic adapter from `drm_info_list` to `int (*print)(struct xe_guc *, struct drm_printer *)`), helper printers `guc_log`, `guc_ctb`, `guc_pc`, and registration lists `vf_safe_debugfs_list`, `pf_only_debugfs_list`, `slpc_debugfs_list`. Dependencies/integration: DRM debugfs, runtime PM guard, GuC CT/log/PC printers, SR-IOV mode checks, and `xe->info.skip_guc_pc`; it exposes state for diagnostics while respecting VF/PF privilege boundaries. Risks/study notes: `guc_debugfs_show()` relies on a specific debugfs directory topology and `d_inode->i_private` pointing at `xe_gt`; if tree layout changes, this lookup path becomes fragile.
