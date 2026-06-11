# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.c`
- Purpose: front-end wrapper and debugfs support for display watermark management across old (`i9xx`) and newer (`skl`) platforms.
- Important symbols/configuration: `intel_update_watermarks()`, `intel_wm_compute()`, `intel_initial_watermarks()`, `intel_atomic_update_watermarks()`, `intel_compute_global_watermarks()`, `intel_wm_plane_visible()`, `intel_print_wm_latency()`, `intel_wm_init()`, and the debugfs latency files.
- Dependencies: dispatches almost everything through `display->funcs.wm`; uses `skl_wm_init()`, `i9xx_wm_init()`, and `skl_watermark_debugfs_register()`. Debugfs paths rely on seq_file and DRM modeset locking.
- Integration role: this file is the common entry point that hides per-generation watermark backends and exposes manual latency override/debug hooks.
- Risks: latency units differ by generation and level, and writable debugfs lets users override the live latency tables directly. `intel_wm_plane_visible()` intentionally treats cursor visibility specially to work around watermark limitations.
- Study notes: the wrapper functions are thin; the most informative parts are the latency conversion comments and the debugfs write path, which show what mutable state exists in `display->wm`.
