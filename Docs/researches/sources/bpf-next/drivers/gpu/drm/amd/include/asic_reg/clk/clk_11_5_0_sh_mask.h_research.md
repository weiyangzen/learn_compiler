# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_sh_mask.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_sh_mask.h`
- Purpose: field definitions for the `11.5.0` clock block.
- Important symbols: PLL request only exposes `FbMult_int` and `FbMult_frac`; bypass controls keep `SEL` and `DIV`; deep-sleep controls split into `CLK3_DS_DIV_ID` and `CLK3_ALLOW_DS`; current counters are full-width.
- Dependencies: direct companion to `clk_11_5_0_offset.h`.
- Integration role: documents a subtle register-layout change from earlier generations by omitting `PllSpineDiv` from the visible PLL fields.
- Risks/study notes: that missing PLL field is the main portability hazard. Reusing `10.x` or `11.0.0` PLL packing logic here would be unsafe.
