# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.c`
- Purpose: DCN3.15 clock-manager implementation, structurally similar to 3.14 but with a different SMU protocol and simpler state model.
- Important symbols: `dcn315_update_clocks`, `dcn315_clk_mgr_construct`, `dcn315_clk_mgr_helper_populate_bw_params`, `UNSUPPORTED_DCFCLK`, `MIN_DPP_DISP_CLK`, watermark-table builders/notifiers, OTG workaround helpers.
- Dependencies: `dcn315_smu.*`, `dcn31` init/equality/DTB helpers, `dcn20_update_clocks_update_dpp_dto`, BIOS `integrated_info`, DMUB notification path, link encoder/tg callbacks.
- Integration role: applies requested display clocks, optionally locks p-state changes by pushing an impossible `dcfclk`, uploads watermarks, and builds bounding-box tables from PMFW DPM data.
- Risks: `new_clocks->dcfclk_khz` is overwritten with `UNSUPPORTED_DCFCLK` when p-state switching is disabled; OTG disable logic depends on current-state link encoder activity; hardcoded default clock table is partially sparse and then backfilled.
- Study notes: this is a bridge generation. Compared with 3.14, it drops explicit Z-state SMU messaging and relies more on inherited `dcn31` helpers.
