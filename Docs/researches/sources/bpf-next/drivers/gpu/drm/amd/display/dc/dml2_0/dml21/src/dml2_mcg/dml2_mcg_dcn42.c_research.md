# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.c`
- Purpose: DCN42-specific min-clock table builder using coarse-grained mapping and an explicit WCK ratio in DRAM bandwidth conversion.
- Important symbols: `mcg_dcn42_build_min_clock_table`, `uclk_to_dram_bw_kbps`, `build_min_clk_table_coarse_grained`.
- Dependencies: reads `soc_bb->clk_table.wck_ratio` in addition to the normal clock tables; includes top-level SoC parameter types.
- Integration role: substitutes for DCN4 MCG when project ID is `dml2_project_dcn42`.
- Risks/study notes: unlike DCN4, this path does not derive a fine-grained table and instead mirrors the FCLK table length, padding UCLK-derived bandwidth with the last UCLK state when FCLK has more entries. The copyright year is `2026`, which distinguishes it as newer code.
