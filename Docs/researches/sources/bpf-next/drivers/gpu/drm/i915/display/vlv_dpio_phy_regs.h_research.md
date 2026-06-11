# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dpio_phy_regs.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dpio_phy_regs.h`
Purpose: register/bitfield map for Valleyview/Cherryview DPIO PHY programming used by DSI/DP/HDMI display code. Important symbols are the address constructors (`_VLV_*`, `_CHV_*`) plus packed-field helpers for PLL, PCS, TX, and common blocks; this file depends on `intel_display_reg_defs.h` for `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`. Integration role is pure ABI-to-hardware description for MMIO/sideband register programming elsewhere; main risk is silent hardware breakage from wrong field packing, and there is one visibly suspicious macro `DPIO_SWING_DEEMPH6P0_SHIFT` that is defined like a value-setting macro and references `x`, so it is worth checking against callers/spec.
