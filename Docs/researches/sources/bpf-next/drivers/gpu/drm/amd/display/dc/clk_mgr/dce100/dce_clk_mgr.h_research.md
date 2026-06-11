# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.h`
Header for the shared DCE clock-manager helpers and constructors. It exposes reusable primitives such as `dce_get_required_clocks_state()`, `dce_set_clock()`, SS helpers, divider math, and constructors used by later DCE-family managers. Integration note: later managers inherit behavior by calling `dce_clk_mgr_construct()` and then overriding only policy pieces.
