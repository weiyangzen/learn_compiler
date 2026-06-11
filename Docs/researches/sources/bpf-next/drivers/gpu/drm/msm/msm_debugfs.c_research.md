# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_debugfs.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_debugfs.c`
- Purpose: debugfs surface for GPU state dumps, KMS snapshots, framebuffer listings, GEM/MM stats, shrinker control, devfreq tuning, and fault-injection helpers.
- Important symbols: `msm_gpu_open/show/release()`, `msm_fb_show()`, `msm_kms_open/show/release()`, `shrink_*`, `stall_reenable_time_get()`, `msm_gem_show()`, `msm_mm_show()`, `msm_debugfs_init()`, and `msm_debugfs_late_init()`.
- Dependencies: `CONFIG_DEBUG_FS`, DRM debugfs helpers, runtime PM, GPU/KMS-specific snapshot helpers, fault-inject framework, and internal GEM/debug modules.
- Integration role: operator and test instrumentation layer; many entries are conditional on GPU or KMS presence.
- Risks: snapshot paths touch live hardware/state and rely on multiple locks. `msm_gpu_open()` calls `pm_runtime_get_sync()` without explicit return-value handling in the visible code. User-triggered `shrink` and fault injection can intentionally perturb the driver.
- Study notes: this file is mostly observability plumbing. The split is “GPU debugfs”, “KMS debugfs”, and “other generic knobs”.
