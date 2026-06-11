# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll_mgr.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll_mgr.h`
Declares the display PLL manager interface and the shared state model used by atomic modesets. Key items are `enum intel_dpll_id` with platform-specific aliasing onto reused numeric IDs, per-platform HW state unions (`i9xx`/`hsw`/`skl`/`bxt`/`icl`/`mpllb`/`cx0pll`/`ltpll`), `struct intel_dpll_state`, `struct dpll_info`, and `struct intel_dpll`; integration points include compute/reserve/release/enable/disable/sanitize/verify helpers and PLL-to-port mapping helpers. Main risk is that many IDs intentionally overlap across generations, so callers must stay platform-scoped; study this with the atomic state lifecycle and how `pipe_mask`, `active_mask`, and `wakeref` reflect logical ownership vs actual enablement.
