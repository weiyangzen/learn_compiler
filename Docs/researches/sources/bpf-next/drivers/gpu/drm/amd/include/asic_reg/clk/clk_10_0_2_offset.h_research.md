# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_offset.h

Source group: `group-001464-055e4257b7c8`
Grouped report: `Docs/researches/groups/group-001464-055e4257b7c8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_offset.h`
- Purpose: register-offset table for `clk_clk1_0_SmuClkDec` at base `0x5b800`; exposes MMIO offsets and `BASE_IDX` values for a `10.0.2` clock block.
- Important symbols: `mmCLK1_CLK_PLL_REQ`, per-clock bypass controls `mmCLK1_CLK{0..3}_BYPASS_CNTL`, `mmCLK1_CLK3_{DFS_CNTL,DS_CNTL,ALLOW_DS}`, status/current counters like `mmCLK1_CLK2_STATUS` and `mmCLK1_CLK{0..3}_CURRENT_CNT`.
- Dependencies: meant to pair with the corresponding `*_sh_mask.h` field definitions; consumers need both offset and bitfield metadata to compose register reads/writes safely.
- Integration role: low-level ABI surface between driver code and ASIC-specific clock hardware programming. `BASE_IDX` is uniformly `1` here, so callers likely route these accesses through one register-bank selector.
- Risks/study notes: this header is version-specific and sparse; only listed registers are safe to reference from this view. Offsets are small relative values, so code must combine them with the block base correctly.
