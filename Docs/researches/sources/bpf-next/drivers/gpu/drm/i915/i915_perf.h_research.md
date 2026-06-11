# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_perf.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf.h`
- Purpose: public internal header for the i915 perf subsystem.
- Important symbols: lifecycle APIs `i915_perf_init/fini/register/unregister`, IOCTL entrypoints `i915_perf_open_ioctl`, `i915_perf_add_config_ioctl`, `i915_perf_remove_config_ioctl`, context init hook `i915_oa_init_reg_state()`, and OA config ref helpers `i915_oa_config_get/put`.
- Dependencies/integration: includes `i915_perf_types.h`, exposes `struct i915_oa_config` refcount handling via `kref`, and is used by other i915 compilation units that need perf entrypoints or OA config lookup.
- Risks: header is thin, but inline `i915_oa_config_get()` depends on callers respecting object lifetime/RCU rules established in `i915_perf.c`.
- Study notes: pair this with `i915_perf_types.h` for structure layout and with `i915_perf.c` for behavior; this file is mostly the subsystem’s internal API surface.
