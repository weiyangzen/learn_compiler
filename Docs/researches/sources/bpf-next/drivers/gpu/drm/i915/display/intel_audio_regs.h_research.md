# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio_regs.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio_regs.h`
- Purpose: MMIO register and bitfield definitions for display audio blocks across G4x, IBX/CPT/VLV, HSW+, DP 2.0, CDCLK timestamping, and audio workarounds.
- Important symbols/configuration: ELD/control regs (`G4X_AUD_CNTL_ST`, `IBX_AUD_CNTL_ST2`, `HSW_AUD_PIN_ELD_CP_VLD`), config/N programming fields (`AUD_CONFIG_*`), M/CTS control, DP 2.0 SDP split (`AUD_DP_2DOT0_CTRL`), pin buffer/CDCLK timestamp regs, `AUD_CONFIG_BE` DSC-related bits, and workaround bits like `DACBE_DISABLE_MIN_HBLANK_FIX`.
- Dependencies: relies on register helper macros from `intel_display_reg_defs.h` such as `_MMIO`, `_MMIO_PIPE`, `_MMIO_TRANS`, `REG_FIELD_PREP`, `REG_BIT`.
- Integration role: ABI-like contract between `intel_audio.c` and hardware; platform-specific audio code uses these symbolic definitions instead of raw constants.
- Risks: many fields are overloaded by generation/pipe/transcoder; mistakes in choosing pipe vs. transcoder addressing are easy and would silently program the wrong hardware block.
- Study notes: worth grouping mentally into three classes: ELD transport, HDMI N/CTS config, and newer WA/timestamp/CDCLK controls.
