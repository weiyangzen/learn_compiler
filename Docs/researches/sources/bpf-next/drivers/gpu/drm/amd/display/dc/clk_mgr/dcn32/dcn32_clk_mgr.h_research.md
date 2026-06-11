# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.h`
- Purpose: exported DCN3.2 clock-manager API surface.
- Important symbols: `dcn32_init_clocks`, `dcn32_clk_mgr_construct`, `dcn32_update_clocks_update_dpp_dto`, `dcn32_clk_mgr_destroy`.
- Dependencies: shared `struct clk_mgr_internal`/`struct dc_state` types from included headers upstream.
- Integration role: declares the entry points used by DC resource creation and cross-file helpers.
- Risks: none in header logic.
- Study notes: this header is intentionally thin; almost all DCN3.2 detail stays private to the `.c` and SMU-message files.
