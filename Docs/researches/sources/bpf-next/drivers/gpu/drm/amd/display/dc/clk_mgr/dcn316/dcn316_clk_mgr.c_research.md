# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_clk_mgr.c`
- Purpose: DCN3.16 clock-manager implementation, again following the same AMD display clock-manager template with 3.16-specific DPM-table interpretation.
- Important symbols: `dcn316_update_clocks`, `dcn316_clk_mgr_construct`, `dcn316_clk_mgr_helper_populate_bw_params`, `find_clk_for_voltage`, watermark helpers, OTG WA, PME WA.
- Dependencies: `dcn316_smu.*`, `dcn31` init/equality/DTB helpers, `dcn20_update_clocks_update_dpp_dto`, BIOS integrated info, DMUB notification, register helper macros.
- Integration role: consumes requested clocks, drives PMFW hard-min clock settings, builds watermarks, and maps SMU DPM voltage/clock arrays into bandwidth tables.
- Risks: `dentist_vco_freq_khz` is hardcoded to `2500000` due bring-up issues, with a fallback comment mismatch (`2400MHz`); DPM parsing assumes valid voltage-to-clock relationships; DTB ref-clock adjustment for SSC is commented out in construct.
- Study notes: the key difference vs 3.14/3.15 is `find_clk_for_voltage`, which builds the clock table by matching SOC voltage levels rather than walking DCFCLK/FCLK more directly.
