# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_offset.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_offset.h`
- Purpose: compact offset header for version `11.0.1`, exposing two `CLK4_0` registers.
- Important symbols: `mmCLK4_0_CLK4_CLK_PLL_REQ` at `0x460e` and `mmCLK4_0_CLK4_CLK2_CURRENT_CNT` at `0x467f`; both use `BASE_IDX` `0`.
- Dependencies: pairs with `clk_11_0_1_sh_mask.h`.
- Integration role: provides just enough address metadata for PLL configuration and clock-count observation on this variant.
- Risks/study notes: unlike earlier files, there is no visible address-block/base-address comment. Offsets are much larger absolute-looking values, so consumers must use the exact access convention intended for this generation.
