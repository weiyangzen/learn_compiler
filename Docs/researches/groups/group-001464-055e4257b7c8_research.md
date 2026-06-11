## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_offset.h`
- Purpose: register-offset table for `clk_clk1_0_SmuClkDec` at base `0x5b800`; exposes MMIO offsets and `BASE_IDX` values for a `10.0.2` clock block.
- Important symbols: `mmCLK1_CLK_PLL_REQ`, per-clock bypass controls `mmCLK1_CLK{0..3}_BYPASS_CNTL`, `mmCLK1_CLK3_{DFS_CNTL,DS_CNTL,ALLOW_DS}`, status/current counters like `mmCLK1_CLK2_STATUS` and `mmCLK1_CLK{0..3}_CURRENT_CNT`.
- Dependencies: meant to pair with the corresponding `*_sh_mask.h` field definitions; consumers need both offset and bitfield metadata to compose register reads/writes safely.
- Integration role: low-level ABI surface between driver code and ASIC-specific clock hardware programming. `BASE_IDX` is uniformly `1` here, so callers likely route these accesses through one register-bank selector.
- Risks/study notes: this header is version-specific and sparse; only listed registers are safe to reference from this view. Offsets are small relative values, so code must combine them with the block base correctly.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_sh_mask.h`
- Purpose: bitfield layout companion for the `10.0.2` clock block; defines `__SHIFT` and `__MASK` constants for register packing/unpacking.
- Important symbols: PLL request fields `FbMult_int`, `PllSpineDiv`, `FbMult_frac`; bypass fields `CLK{0,1,2,3}_BYPASS_SEL` and `_DIV`; deep-sleep controls `CLK3_DS_DIV_ID`, `CLK3_ALLOW_DS`; full-width `CURRENT_COUNT` masks for counters.
- Dependencies: relies on the register names from `clk_10_0_2_offset.h`; useful only when matched with those offsets.
- Integration role: enables driver code to update individual fields without hardcoding literal shifts/masks, which is critical for stable ASIC programming.
- Risks/study notes: field coverage is selective. `CLK3_DFS_CNTL` and `CLK2_STATUS` appear in the offset header but have no masks here, so any consumer touching them needs definitions from elsewhere or raw-bit handling.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_offset.h`
- Purpose: minimal offset header for `clk_clk3_0_SmuClkDec` at base `0x5c800` for ASIC version `11.0.0`.
- Important symbols: only two registers are exposed, `mmCLK3_0_CLK3_CLK_PLL_REQ` and `mmCLK3_0_CLK3_CLK2_DFS_CNTL`, both with `BASE_IDX` `3`.
- Dependencies: paired with `clk_11_0_0_sh_mask.h` for field-level access.
- Integration role: suggests this subset only needs PLL programming and one DFS control register for this generation.
- Risks/study notes: the namespace changes to `CLK3_0_CLK3_*`, and `BASE_IDX` differs from prior versions; code must not assume cross-generation naming or bank indices.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_sh_mask.h`
- Purpose: field definitions for the two `11.0.0` clock registers exposed in the paired offset header.
- Important symbols: PLL fields match the older pattern (`FbMult_int`, `PllSpineDiv`, `FbMult_frac`), while `CLK3_0_CLK3_CLK2_DFS_CNTL` contains a single `CLK2_DIVIDER` field with mask `0x7F`.
- Dependencies: direct companion to `clk_11_0_0_offset.h`.
- Integration role: keeps per-generation bit encodings local even when semantics look similar to earlier hardware.
- Risks/study notes: this file is intentionally narrow; any attempt to treat `DFS_CNTL` as having richer fields would be unsupported by the visible definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_offset.h`
- Purpose: compact offset header for version `11.0.1`, exposing two `CLK4_0` registers.
- Important symbols: `mmCLK4_0_CLK4_CLK_PLL_REQ` at `0x460e` and `mmCLK4_0_CLK4_CLK2_CURRENT_CNT` at `0x467f`; both use `BASE_IDX` `0`.
- Dependencies: pairs with `clk_11_0_1_sh_mask.h`.
- Integration role: provides just enough address metadata for PLL configuration and clock-count observation on this variant.
- Risks/study notes: unlike earlier files, there is no visible address-block/base-address comment. Offsets are much larger absolute-looking values, so consumers must use the exact access convention intended for this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_sh_mask.h`
- Purpose: bitfield companion for the two exposed `11.0.1` registers.
- Important symbols: PLL request fields remain `FbMult_int`, `PllSpineDiv`, `FbMult_frac`; `CLK2_CURRENT_CNT` is a full-width `CURRENT_COUNT`.
- Dependencies: tied to `clk_11_0_1_offset.h`.
- Integration role: preserves generation-local naming (`CLK4_0_CLK4_*`) while keeping field extraction explicit.
- Risks/study notes: only one counter register is described here, so this header cannot support broader clock telemetry without additional definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_offset.h`
- Purpose: fuller offset map for `clk_clk1_0_SmuClkDec` at base `0x5c000` for version `11.5.0`.
- Important symbols: PLL request; per-clock bypass controls for clocks 0-3; `CLK3_DS_CNTL` and `CLK3_ALLOW_DS`; current counters `CLK{0..3}_CURRENT_CNT`. Every `BASE_IDX` is `0`.
- Dependencies: intended to be consumed with `clk_11_5_0_sh_mask.h`.
- Integration role: resembles the `10.0.2` register set but uses a different naming prefix and different numeric offsets, so it is a separate ASIC contract rather than a drop-in alias.
- Risks/study notes: there is no `PllSpineDiv` register offset difference, but the paired mask file drops that field from PLL layout; consumers must obey the actual mask header for this revision.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_sh_mask.h`
- Purpose: field definitions for the `11.5.0` clock block.
- Important symbols: PLL request only exposes `FbMult_int` and `FbMult_frac`; bypass controls keep `SEL` and `DIV`; deep-sleep controls split into `CLK3_DS_DIV_ID` and `CLK3_ALLOW_DS`; current counters are full-width.
- Dependencies: direct companion to `clk_11_5_0_offset.h`.
- Integration role: documents a subtle register-layout change from earlier generations by omitting `PllSpineDiv` from the visible PLL fields.
- Risks/study notes: that missing PLL field is the main portability hazard. Reusing `10.x` or `11.0.0` PLL packing logic here would be unsafe.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_15_0_0_offset.h`
- Purpose: offset header for a newer `clk_clk8_0_SmuClkDec` block at base `0x6e000`; covers five clocks instead of four.
- Important symbols: per-clock `regCLK8_CLK{0..4}_DS_CNTL`, `regCLK8_CLK{0..4}_BYPASS_CNTL`, measurement config/status `regCLK8_CLK_TICK_CNT_{CONFIG_REG,STATUS}`, and current counters `regCLK8_CLK{0..4}_CURRENT_CNT`.
- Dependencies: pairs with `clk_15_0_0_sh_mask.h`. Naming switches from `mm...` to `reg...`, which consumers must treat as a generation-specific API detail.
- Integration role: expands the block from simple per-clock control into explicit tick-counter configuration/status, suggesting more structured clock measurement support.
- Risks/study notes: no PLL request register is present in this visible header, unlike older generations. Code must not assume PLL programming exists in the same block layout.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/clk/clk_15_0_0_sh_mask.h`
- Purpose: field layout for the `15.0.0` clock block, especially DS and measurement control.
- Important symbols: `CLK8_CLK_TICK_CNT_CONFIG_REG__TIMER_THRESHOLD`; bypass selectors for clocks 0-4; each `CLKx_DS_CNTL` now combines `CLKx_DS_DIV_ID` and `CLKx_ALLOW_DS` in one register.
- Dependencies: companion to `clk_15_0_0_offset.h`.
- Integration role: shows a structural evolution from earlier generations where allow-DS and DS-div fields could live in separate registers. This matters for any generic clock-control abstraction.
- Risks/study notes: no masks are provided for `CLK_TICK_CNT_STATUS` or `CURRENT_CNT` here, despite offsets existing. Counter readout/status interpretation therefore depends on other headers or raw access conventions not visible in this subset.
