# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.h

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.h`
Header exporting DCE112 constructor and its clock-programming helpers. It is the interface used by DCE120 and possibly other code that wants direct dispclk/dprefclk programming. Study point: unlike DCE100/DCE110 headers, this one exposes separate helper entrypoints for clock subtypes.
