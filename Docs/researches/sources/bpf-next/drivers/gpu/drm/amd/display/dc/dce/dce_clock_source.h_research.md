# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.h

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_clock_source.h`
- Purpose: register-list macros, field descriptors, concrete `dce110_clk_src` state, and constructor declarations for DCE/DCN clock sources.
- Important symbols/config: `CS_COMMON_REG_LIST_*`, `CS_COMMON_MASK_SH_LIST_*`, `struct dce110_clk_src_regs`, `struct dce110_clk_src_shift`, `struct dce110_clk_src_mask`, `struct dce110_clk_src`, `struct pixel_rate_range_table_entry`.
- Integration role / risks / study notes: this header is the per-ASIC binding layer for the generic clock-source code; note that DTO register arrays are sized by `MAX_PIPES`, and that the same struct carries both old PLL state and newer DP DTO registers, so generation-specific unused fields are expected.
