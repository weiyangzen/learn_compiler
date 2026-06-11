# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.h`
- Purpose: DCN3.16 SMU ABI definitions for DPM clocks, watermark rows, WCK ratio, and idle optimization.
- Important symbols: `DpmClocks_316_t`, `DfPstateTable_t` with `WckRatio`, `WCK_RATIO_e`, `struct dcn316_watermarks`, table IDs, SMU function prototypes.
- Dependencies: `os_types.h`.
- Integration role: shared layout contract between PMFW mailbox transfers and clock-table population logic.
- Risks: array sizes are larger than 3.15 (`8` clock levels for many domains), so cross-generation reuse must respect structure differences.
- Study notes: this header explains why `dcn316_clk_mgr_helper_populate_bw_params` can compute max dispclk/dppclk globally but map DCFCLK/SOCCLK by voltage.
