# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c`
DCE112/VI-era clock-manager specialization. It switches display-clock programming to BIOS `set_dce_clock`, separates helpers for dispclk vs dprefclk programming, uses a larger max-clock table, and reuses DCE11 pplib display-requirement logic in `dce112_update_clocks()`. Main risks are the same 15% patched-dispclk workaround, plus suspicious `USE_GENLOCK_AS_SOURCE_FOR_DPREFCLK` checks against `CLOCK_SOURCE_COMBO_DISPLAY_PLL0` even though the visible code sets `pll_id = CLOCK_SOURCE_ID_DFS`, making that flag path effectively dead here.
