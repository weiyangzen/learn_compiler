# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.c`
- Purpose: owns GuC log buffer sizing, allocation, relayfs plumbing, overflow accounting, flush/ack protocol, runtime verbosity control, and hex-dump support.
- Important symbols/config: per-build default sizes, section sizing helpers, combined log-buffer layout, relay callbacks, `intel_guc_check_log_buf_overflow()`, `intel_guc_log_create/destroy`, relay open/start/flush/close, and `intel_guc_log_dump()/info()`.
- Dependencies/integration: integrates with GuC actions, runtime PM, relayfs/debugfs, WC mappings and `i915_memcpy_from_wc`, and excludes capture logs from relay snapshots because capture is handled separately by `intel_guc_capture`.
- Risks/study notes: correctness depends on copying uncached shared state once and acknowledging flushes in order; relay buffer management is intentionally no-overwrite; visible semantics around `intel_guc_log_relay_created()` returning `buf_addr` are worth double-checking because that name suggests relay state while the value tracks base log mapping.
