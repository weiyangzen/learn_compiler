# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.c`
Very small adapter exposing SmartMux switching through the clock manager API. `dcn30m_set_smartmux_switch()` just converts `clk_mgr` to `clk_mgr_internal` and forwards to the SMU-message helper.
