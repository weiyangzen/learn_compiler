# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy_regs.h

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy_regs.h`
- Purpose: MMIO register and bitfield definitions for Synopsys PHY MPLLB/TX controls.
- Important symbols/configuration:
  - Base/register address builders: `_SNPS_PHY_*`, `_MMIO_SNPS`, `_MMIO_SNPS_LN`.
  - PLL registers: `SNPS_PHY_MPLLB_CP`, `DIV`, `FRACN1`, `FRACN2`, `SSCEN`, `SSCSTEP`, `DIV2`, `REF_CONTROL`.
  - TX controls: `SNPS_PHY_TX_REQ`, `SNPS_PHY_TX_EQ`.
  - Bitfield macros define the software-visible encoding used throughout `intel_snps_phy.c` and `intel_snps_hdmi_pll.c`.
- Dependencies: `intel_display_reg_defs.h` for MMIO/register-field helpers.
- Integration role: serves as the hardware register ABI for SNPS PHY programming and readback.
- Risks:
  - Address macros are nontrivial; errors in base-offset math would corrupt unrelated MMIO.
  - All higher-level PLL tables and algorithms assume these field widths/shifts exactly match hardware.
- Study notes:
  - This header is the glue between computed/table PLL state structs and actual MMIO writes.
  - `SNPS_PHY_TX_EQ_*` fields explain how signal-level tables are packed per lane.
