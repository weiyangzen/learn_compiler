# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_sh_mask.h

Source group: `group-001472-c396065e63eb`
Grouped report: `Docs/researches/groups/group-001472-c396065e63eb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_sh_mask.h`

Purpose: bitfield companion header for the same DPCS 4.0.0 register set. It defines `__SHIFT` and `_MASK` macros for packing/unpacking individual fields within the offsets named in the sibling offset header.

Important symbols/configuration:
- Clock/reset/control fields: `DCIO_CLOCK_CNTL__*`, `DC_REF_CLK_CNTL__*`, `DCIO_SOFT_RESET__*`, `DPCS_DCIO_TEST_CLK_SRC__*`.
- Link/PHY routing fields: `UNIPHY{A..E}_LINK_CNTL__UNIPHY_CHANNEL{0..3}_INVERT_*` and `UNIPHY{A..E}_CHANNEL_XBAR_CNTL__UNIPHY_CHANNEL{0..3}_XBAR_SOURCE_*`, `DOUT_PHY_CHANNEL*_EN_*`.
- Status/debug fields: `INTERCEPT_STATE__*`, `DCIO_TEST_DEBUG_INDEX__*`, `DBG_OUT_CNTL__*`, `DCIO_DEBUG_CONFIG__*`.
- DDC/AUX pad control is extensive: every `DC_GPIO_DDC{1..5}` bank exposes mask/input/output-enable/output-value fields; AUX control blocks expose polarity, pad mode, comparator selection, termination, DP/DN swap, hysteresis, VOD tuning, and I2C mode/pad power settings.
- Power/backlight-related fields appear in `DC_GPIO_PWRSEQ{0,1}_EN__*`, linking GPIO behavior to VSYNC/display selection.

Dependencies and integration role:
- Depends on the register names in usage sites but not textually on the offset header.
- Intended for low-level register programming helpers/macros that combine `SHIFT` and `MASK` in read/modify/write sequences.
- ABI/tooling relevance is strong: these constants define the hardware programming contract for this ASIC generation and are effectively part of the driver-to-hardware interface.

Risks:
- The header is mechanically repetitive; copy/paste mistakes would be hard to spot and could misprogram hardware.
- Many fields are single-bit enables/polarity/swap controls on physical links and AUX lines; wrong use can break display detection, AUX transactions, or lane mapping.
- Some masks use full-width `0xFFFFFFFFL`; callers must ensure correct integer width/sign handling in C expressions.
- The presence of masks for `UNIPHYF/G` soft reset and AUX1-6 controls, while the offset file excerpt only showed subsets, means consumers must correlate carefully with the actual register availability for this revision.

Study notes:
- Best read alongside actual register access helpers to see the packing convention used in this tree.
- The naming shows clear hardware domains: DDC GPIO state (`A`/`EN`/`Y`), pad electrical tuning (`*_AUX_CTRL_*`), PHY routing/inversion, and board strap/debug/reset handling.
- For reverse-engineering behavior, `INTERCEPT_STATE`, `PHY_AUX_CNTL`, and `DC_GPIO_AUX_CTRL_{3,4,5}` are the densest, most behavior-bearing definitions in this excerpt.
