## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield mask/shift header for DPCS 4.2.0. The file is generated-style C preprocessor data: it defines `__SHIFT` and `_MASK` constants for 16-bit hardware registers, with no executable logic.

Purpose: provide symbolic bit positions and masks for display/PHY control registers so driver code can compose, extract, and update MMIO/register values without hard-coded bit constants.

Important visible symbol families:
- `DPCSSYS_CR0_RAWAONLANE2_*`, `RAWAONLANE3_*`, and `RAWAONLANEX_*`: lane-local raw always-on lane register fields. The chunk transitions from lane 2 tail into full lane 3 definitions, then generic lane X equivalents.
- RX adaptation/calibration fields: `RX_ADPT_*`, `DFE_*`, `RX_DCC_CAL_*`, `RX_SIGDET_*`, `RX_VREFGEN_*`, `RX_OVRD_OUT_*`.
- TX/DCC fields: `TX_DCC_BANK_ADDR`, `TX_DCC_BANK_DATA`, `TX_DCC_CONT`, `TX_DCC_CONFIG`.
- MPLL/clock fields: `MPLL_DISABLE`, `MPLL_BG_CTL`, `MPLLA_*`, `MPLLB_*`, `*_SSC_*`, `*_DIV_CLK_*`, `*_HDMI_CLK_*`.
- Supervisor block fields: `DPCSSYS_CR0_SUPX_DIG_*` and `DPCSSYS_CR0_SUPX_ANA_*`, covering ID codes, reference clock overrides, RTUNE calibration, bandgap/prescaler controls, ASIC input mirrors, MPLL power state/status, timers, and analog PLL controls.

Dependency/integration role:
- This header is intended to be included by AMD DRM display/PHY code alongside address-definition headers. The visible constants are ABI-like hardware interface definitions: changing a mask or shift changes register programming behavior.
- Constants follow the common AMD register style: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Callers likely use these with register read/modify/write helper macros elsewhere.
- No type definitions, functions, structs, includes, or guards are visible in this chunk.

Risks:
- Values are dense hardware contracts; accidental edits can silently break PHY bring-up, link training, signal detection, PLL power sequencing, or calibration.
- Many fields are repeated across lane-specific and generic-lane variants. Manual edits risk inconsistencies between `LANE3` and `LANEX`.
- Several fields expose override enables and calibration shortcuts, such as `FAST_*`, `*_OVRD_EN`, `MPLL_CAL_OVRD_EN`, and `SKIP_TX_RTUNE_CAL`; misuse by caller code could bypass normal hardware sequencing.
- Reserved masks are explicitly defined and should generally be preserved during writes unless hardware documentation says otherwise.

Study notes:
- Most registers are 16-bit wide, with masks ending at `0x0000FFFFL`; reserved upper-bit masks show field widths clearly.
- The lane blocks are structurally repetitive: study one lane-local block first, then compare lane-specific suffixes.
- `SUPX` appears to aggregate shared supervisor/PLL/reference-clock controls, while `RAWAONLANE*` blocks are per-lane RX/TX adaptation and calibration controls.
- Treat this as generated register metadata, not hand-authored behavior. The useful analysis target is consistency and correct use by driver code, not local control flow.
