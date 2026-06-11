# Research: sources/bpf-next/drivers/gpu/drm/i915/display/bxt_dpio_phy_regs.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/bxt_dpio_phy_regs.h`
- Purpose: register definitions for Intel Broxton DPIO PHY/PLL/common-lane/PCS/TX blocks.
- Important symbols/config: address-selection macros (`BXT_PHY_BASE`, `_BXT_PHY_CH`, lane offsets) abstract per-PHY/per-channel register layout; numerous `REG_FIELD_PREP` masks model PLL divisors, calibration, swing/de-emphasis, and power controls.
- Dependencies: `intel_display_reg_defs.h` MMIO/register helper macros.
- Integration role: low-level hardware description used by Broxton display PHY programming code elsewhere in i915.
- Risks/study notes: macros encode nontrivial topology assumptions about PHY/channel/lane mapping; misuse of `_PICK_EVEN_2RANGES`/`_PIPE` inputs would target wrong MMIO addresses.
