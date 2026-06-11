# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gpu_error.c`
Purpose and integration: GPU hang/error capture, serialization, export, and cleanup. It builds `i915_gpu_coredump` structures containing GT/engine registers, captured VMAs, GuC state, device/runtime metadata, params, and display snapshots, then exposes them via debugfs and sysfs.

Important symbols/config: formatting path uses `drm_i915_error_state_buf` and scatterlists via `err_print_to_sgl()`/`i915_gpu_coredump_copy_to_buffer()`. Capture path starts at `i915_capture_error_state()`, then `i915_gpu_coredump()` / `__i915_gpu_coredump()` / `intel_gt_coredump_alloc()` / `capture_engine()` and VMA compression helpers. `CONFIG_DRM_I915_COMPRESS_ERROR` switches between zlib compression and raw page copies. Export hooks are `i915_gpu_error_debugfs_register()` and `i915_gpu_error_sysfs_setup()`. Reset/disable control lives in `i915_reset_error_state()` and `i915_disable_error_state()`.

Risks and study notes: this is highly concurrent and memory-sensitive code, often running near reset/hang paths. It uses opportunistic allocation (`ALLOW_FAIL`, emergency pools), RCU/reference management, GT/engine-specific register snapshots, and configuration-dependent capture scope. Comments note a sysfs partial-read race if the stored dump changes between reads. For study, focus first on capture object graphs in `i915_gpu_error.h`, then on the three phases here: collect, serialize, expose.
