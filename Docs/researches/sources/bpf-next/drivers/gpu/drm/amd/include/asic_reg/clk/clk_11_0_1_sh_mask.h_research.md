# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_sh_mask.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_sh_mask.h`
- Purpose: bitfield companion for the two exposed `11.0.1` registers.
- Important symbols: PLL request fields remain `FbMult_int`, `PllSpineDiv`, `FbMult_frac`; `CLK2_CURRENT_CNT` is a full-width `CURRENT_COUNT`.
- Dependencies: tied to `clk_11_0_1_offset.h`.
- Integration role: preserves generation-local naming (`CLK4_0_CLK4_*`) while keeping field extraction explicit.
- Risks/study notes: only one counter register is described here, so this header cannot support broader clock telemetry without additional definitions.
