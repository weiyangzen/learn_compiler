# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_sh_mask.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_sh_mask.h`
- Purpose: bitfield layout companion for the `10.0.2` clock block; defines `__SHIFT` and `__MASK` constants for register packing/unpacking.
- Important symbols: PLL request fields `FbMult_int`, `PllSpineDiv`, `FbMult_frac`; bypass fields `CLK{0,1,2,3}_BYPASS_SEL` and `_DIV`; deep-sleep controls `CLK3_DS_DIV_ID`, `CLK3_ALLOW_DS`; full-width `CURRENT_COUNT` masks for counters.
- Dependencies: relies on the register names from `clk_10_0_2_offset.h`; useful only when matched with those offsets.
- Integration role: enables driver code to update individual fields without hardcoding literal shifts/masks, which is critical for stable ASIC programming.
- Risks/study notes: field coverage is selective. `CLK3_DFS_CNTL` and `CLK2_STATUS` appear in the offset header but have no masks here, so any consumer touching them needs definitions from elsewhere or raw-bit handling.
