# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/debugfs.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/debugfs.c`
- Purpose: exposes GVT/vGPU debugfs nodes for MMIO diffing, non-privileged batch-buffer scan control, status reporting, and tracked-MMIO counts.
- Important symbols/config: `vgpu_mmio_diff_show()`, `vgpu_scan_nonprivbb_{get,set}`, `vgpu_status_get`, `intel_gvt_debugfs_add_vgpu()`, `intel_gvt_debugfs_init()`.
- Dependencies/integration: uses debugfs, seq_file, tracked-MMIO iteration, runtime MMIO access wrappers, scheduler lock, and vGPU status bits. It provides operator visibility and runtime tuning hooks.
- Risks/study notes: `scan_nonprivbb` and `status` use `debugfs_create_file_unsafe`; MMIO diff allocates list nodes under `GFP_ATOMIC` while walking tracked registers; diff output sorts offsets before printing.
