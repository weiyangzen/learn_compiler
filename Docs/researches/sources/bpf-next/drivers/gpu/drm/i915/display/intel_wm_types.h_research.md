# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm_types.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm_types.h`
- Purpose: shared data types for watermark computations and DDB bookkeeping.
- Important symbols/configuration: `ilk_wm_values`, `g4x_pipe_wm`, `g4x_sr_wm`, `vlv_wm_values`, `g4x_wm_values`, `skl_ddb_entry`, plus inline helpers `skl_ddb_entry_size()` and `skl_ddb_entry_equal()`.
- Dependencies: includes `intel_display_limits.h` for `I915_MAX_PLANES`.
- Integration role: common struct vocabulary for platform-specific watermark code; encapsulates the computed values later programmed into hardware.
- Risks: these structs encode platform-specific layouts directly, so cross-generation reuse must be deliberate. `skl_ddb_entry` treats `end` as exclusive, which is easy to misuse.
- Study notes: the file is mostly passive data layout; the two inline helpers reveal the intended DDB semantics.
