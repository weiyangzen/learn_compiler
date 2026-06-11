# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_offset.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_offset.h`
- Purpose: fuller offset map for `clk_clk1_0_SmuClkDec` at base `0x5c000` for version `11.5.0`.
- Important symbols: PLL request; per-clock bypass controls for clocks 0-3; `CLK3_DS_CNTL` and `CLK3_ALLOW_DS`; current counters `CLK{0..3}_CURRENT_CNT`. Every `BASE_IDX` is `0`.
- Dependencies: intended to be consumed with `clk_11_5_0_sh_mask.h`.
- Integration role: resembles the `10.0.2` register set but uses a different naming prefix and different numeric offsets, so it is a separate ASIC contract rather than a drop-in alias.
- Risks/study notes: there is no `PllSpineDiv` register offset difference, but the paired mask file drops that field from PLL layout; consumers must obey the actual mask header for this revision.
