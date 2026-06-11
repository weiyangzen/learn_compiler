# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.c`
- Purpose: exposes GuC log dumps, load-error dumps, log-level control, and relay start/flush semantics through debugfs.
- Important symbols: dynamic dump-size estimators, `guc_log_dump_show`, `guc_load_err_log_dump_show`, `guc_log_level_fops`, and `guc_log_relay_fops` with “write `1` to start, anything else to flush”.
- Dependencies/integration: thin wrapper over `intel_guc_log_*`; gated by `intel_guc_is_supported()` and `intel_guc_is_ready()`; uses `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE_WITH_SIZE` so seq buffers scale with mapped object size.
- Risks/study notes: dump-size math is approximate and guarded by `seq_has_overflowed()` warnings; relay open depends on the underlying `intel_guc_log_relay_open()` state model, so that path is worth tracing alongside `intel_guc_log_relay_created()` in the core log code.
