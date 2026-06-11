# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.c`
Base DCE clock-manager implementation shared by DCE6/8-era families. Important logic includes max-clock state tables, DENTIST divider math, DP refclk adjustment for spread spectrum, deriving required power states from context bandwidth and pixel clocks, BIOS display-clock programming through `program_display_engine_pll`, and integrated-info / SS parsing from VBIOS. This file is the policy bridge between display bandwidth state and BIOS/pplib clock programming; main risks are pervasive clock-unit thresholds and fallback constants, plus SS parsing order that can overwrite DP refclk behavior based on whichever BIOS SS entry succeeds.
