# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.c`
- Purpose: builds per-platform GuC error-capture register lists, caches ADS input blobs, parses GuC capture-log output, and matches parsed capture nodes back to `intel_engine_coredump` instances.
- Important symbols: static register tables (`gen8_*`, `xe_lp_*`), `MAKE_REGLIST`, `guc_capture_get_device_reglist()`, ADS cache helpers (`intel_guc_capture_getlist*`), ring-parser helpers (`guc_capture_log_get_*`), prealloc node pool, and `intel_guc_capture_get_matching_node()`/`intel_guc_capture_print_engine_node()`.
- Dependencies/integration: consumes GuC log capture buffer via `intel_guc_log_*`, uses engine/class IDs from `intel_guc_fwif.h`, feeds i915 error-state printing/coredump flow, and conditionally exposes pretty-printing under `CONFIG_DRM_I915_CAPTURE_ERROR`.
- Risks/study notes: platform tables and steered-register expansion are ABI-sensitive; parsed lists are clipped to `max_mmio_per_node` and old outlist nodes can be stolen under pressure; `guc_capture_reg_to_str()` visibly ignores its `class` parameter and keys lookup by `id`, worth checking when studying non-render naming paths.
