# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/clk_mgr.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/clk_mgr.c`
Top-level clock-manager factory and shared helpers. `dc_clk_mgr_create()` selects a concrete constructor by `chip_family` and sometimes `hw_internal_rev`/`dce_version`; `dc_destroy_clk_mgr()` dispatches matching teardown for some families, while `clk_mgr_helper_get_active_display_cnt()`, `clk_mgr_helper_get_active_plane_cnt()`, and optimized-power-state entry/exit manage common state and eDP PSR/replay coordination. Risks include visible constructor asymmetry in some branches returning a zeroed base without an obvious constructor, and destroy-side assumptions that one destroy routine is compatible with multiple constructors.
