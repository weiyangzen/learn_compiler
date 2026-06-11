# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cdclk.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cdclk.h`
- Purpose: public interface and shared types for CDCLK management.
- Important symbols: `struct intel_cdclk_config`, atomic accessors `intel_atomic_get_cdclk_state()` / old/new macros, lifecycle hooks `intel_cdclk_init_hw()`, `intel_cdclk_uninit_hw()`, `intel_cdclk_init()`, validation/programming hooks `intel_cdclk_atomic_check()`, `intel_set_cdclk_pre_plane_update()`, `intel_set_cdclk_post_plane_update()`, and helper queries like `intel_cdclk_logical()`, `intel_cdclk_actual()`, `intel_cdclk_pmdemand_needs_update()`.
- Integration role: this header is the contract between CDCLK core logic and the wider display pipeline, especially atomic check, PM-demand, DBUF coordination, and prefill calculations.
- Risks/study notes: `joined_mbus` is explicitly valid only on Xe2LPD+, so callers must not generalize it. The old/new-state macros assume the caller is operating inside an `intel_atomic_state` context.
