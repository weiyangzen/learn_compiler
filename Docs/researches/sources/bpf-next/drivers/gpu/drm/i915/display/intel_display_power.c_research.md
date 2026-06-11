# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.c

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power.c`
- Purpose: top-level display power-domain manager. It tracks logical domain refcounts, translates them into power-well operations, manages async deferred puts, computes allowed DC states from platform + params, and runs platform-specific init/suspend/resume sequences.
- Important symbols: `intel_display_power_get()/put()/get_if_enabled()`, `__intel_display_power_put_async()`, `intel_power_domains_init()/enable()/disable()/suspend()/resume()`, `intel_display_power_set_target_dc_state()`, `intel_display_power_ddi_*_domain()` and AUX-domain mapping helpers.
- Core data flow: callers take a runtime-PM wakeref, then `__intel_display_power_get_domain()` walks all wells covering a logical domain with `for_each_power_domain_well()`. Release is symmetric, with optional delayed disable via `async_put_work`, `async_put_domains[]`, and `async_put_wakeref`.
- Concurrency/dependencies: nearly all mutable domain state is protected by `power_domains->lock`. The file depends heavily on `intel_display_power_well.*`, runtime PM (`intel_display_rpm_*`), platform helpers (`intel_cdclk`, `intel_dmc`, `intel_combo_phy`, `intel_parent`, etc.), and register accessors.
- Platform integration: `intel_power_domains_init_hw()` dispatches to `icl_display_core_init()`, `bxt_display_core_init()`, `skl_display_core_init()`, or older platform paths. The later file-local tables map ports/AUX channels to logical power domains for different display generations.
- Configuration role: `display->params.disable_power_well` is sanitized into a boolean, and `display->params.enable_dc` feeds `get_allowed_dc_mask()`, which constrains deep display C-state policy.
- Risks: async put state is nontrivial; correctness relies on the two pending masks staying disjoint and matching `domain_use_count[]`. Multiple comments note races and firmware-controlled behavior, especially around DC states, DBUF, DMC, and Type-C cold exits. Many paths silently assume platform tables and `lookup_power_well()` return valid wells.
- Study notes: read in layers: first `intel_display_power_get/put`, then async put machinery, then init/suspend/resume, then the port/AUX mapping helpers at the bottom. The debug-runtime-PM blocks are valuable because they encode intended invariants.
