# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_sh_mask.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_sh_mask.h`
- Purpose: field definitions for the two `11.0.0` clock registers exposed in the paired offset header.
- Important symbols: PLL fields match the older pattern (`FbMult_int`, `PllSpineDiv`, `FbMult_frac`), while `CLK3_0_CLK3_CLK2_DFS_CNTL` contains a single `CLK2_DIVIDER` field with mask `0x7F`.
- Dependencies: direct companion to `clk_11_0_0_offset.h`.
- Integration role: keeps per-generation bit encodings local even when semantics look similar to earlier hardware.
- Risks/study notes: this file is intentionally narrow; any attempt to treat `DFS_CNTL` as having richer fields would be unsupported by the visible definitions.
