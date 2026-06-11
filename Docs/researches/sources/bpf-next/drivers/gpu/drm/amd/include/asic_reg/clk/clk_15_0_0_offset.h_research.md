# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_15_0_0_offset.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_15_0_0_offset.h`
- Purpose: offset header for a newer `clk_clk8_0_SmuClkDec` block at base `0x6e000`; covers five clocks instead of four.
- Important symbols: per-clock `regCLK8_CLK{0..4}_DS_CNTL`, `regCLK8_CLK{0..4}_BYPASS_CNTL`, measurement config/status `regCLK8_CLK_TICK_CNT_{CONFIG_REG,STATUS}`, and current counters `regCLK8_CLK{0..4}_CURRENT_CNT`.
- Dependencies: pairs with `clk_15_0_0_sh_mask.h`. Naming switches from `mm...` to `reg...`, which consumers must treat as a generation-specific API detail.
- Integration role: expands the block from simple per-clock control into explicit tick-counter configuration/status, suggesting more structured clock measurement support.
- Risks/study notes: no PLL request register is present in this visible header, unlike older generations. Code must not assume PLL programming exists in the same block layout.
