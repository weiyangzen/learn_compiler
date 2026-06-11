# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_offset.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_offset.h`
- Purpose: minimal offset header for `clk_clk3_0_SmuClkDec` at base `0x5c800` for ASIC version `11.0.0`.
- Important symbols: only two registers are exposed, `mmCLK3_0_CLK3_CLK_PLL_REQ` and `mmCLK3_0_CLK3_CLK2_DFS_CNTL`, both with `BASE_IDX` `3`.
- Dependencies: paired with `clk_11_0_0_sh_mask.h` for field-level access.
- Integration role: suggests this subset only needs PLL programming and one DFS control register for this generation.
- Risks/study notes: the namespace changes to `CLK3_0_CLK3_*`, and `BASE_IDX` differs from prior versions; code must not assume cross-generation naming or bank indices.
