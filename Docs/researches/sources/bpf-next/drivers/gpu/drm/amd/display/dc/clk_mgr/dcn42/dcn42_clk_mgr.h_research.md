# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.h`
- Purpose: public internal header for the DCN4.2 clock manager.
- Important symbols/configuration:
  - `NUM_CLOCK_SOURCES 5`, `DCN42_CLKIP_REFCLK 48000`.
  - `struct dcn42_smu_watermark_set`, `struct dcn42_ss_info_table`, `struct clk_mgr_dcn42`.
  - Prototypes for normal/FPGA init-update flows, watermark helpers, SMU table pulls, DPP/DTB DTO helpers, SS helpers, and max-clock queries.
- Dependencies: `clk_mgr_internal.h`, plus forward use of DC core types and `struct dcn42_smu_dpm_clks`.
- Integration role: shared declaration surface for `dcn42_clk_mgr.c` and its sibling SMU code.
- Risks:
  - The header declares `dcn42_has_active_display()` twice.
  - `dcn42_get_active_display_cnt_wa()` is declared here but no implementation is visible in this prompt.
  - Many helpers are exposed that are really implementation details of the `.c` file.
- Study notes: compared with DCN401, this header exports more helper-level functions directly, reflecting a less encapsulated implementation.
