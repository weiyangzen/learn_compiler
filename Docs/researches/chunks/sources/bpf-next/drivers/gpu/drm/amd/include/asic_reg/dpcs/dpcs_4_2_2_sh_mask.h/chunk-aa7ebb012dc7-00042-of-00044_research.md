## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated AMDGPU register bitfield header for DPCS 4.2.2 hardware. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible region covers DisplayPort/PHY lane and supervisor (`SUPX`) register fields, especially RAWAON lane 2/3/lane-X receiver adaptation, signal detection, DCC calibration, MPLL/PLL control, bandgap/reference clock, RTUNE, and analog PLL controls.

Important symbols follow a consistent pattern:

- `DPCSSYS_CR4_RAWAONLANE2_*`, `DPCSSYS_CR4_RAWAONLANE3_*`, and `DPCSSYS_CR4_RAWAONLANEX_*`: per-lane or lane-template register field definitions.
- `...__FIELD__SHIFT`: bit offset for a field.
- `...__FIELD_MASK`: bitmask for the field, usually 16-bit-wide register masks with `L` suffix.
- Repeated lane fields include RX adaptation values (`RX_ADPT_*`, `DFE_TAP*`, `CTLE`, `VGA`, `ATT`), calibration codes (`CAL_IOFF_CODE`, `RX_DCC_CAL_*`), signal-detect controls (`RX_SIGDET_*`, `SIGDET_OUT_*`), override controls (`*_OVRD_*`), and status bits (`INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `LANE_CMNCAL_*`).
- `DPCSSYS_CR4_SUPX_DIG_*` covers shared supervisor digital control: IDCODE, refclk override, MPLLA/MPLLB clock/divider/HDMI override, PLL fractional-N and SSC parameters, ASIC input mirrors, MPLL power-control state/timers/calibration, bandgap power-up timing, and RTUNE control/status/set values.
- `DPCSSYS_CR4_SUPX_ANA_*` covers analog-side supervisor/MPLL controls such as prescaler, RTUNE analog control, bandgap settings, PLL misc/override/ATB/control/reserved registers for MPLLA/MPLLB.

Dependencies are implicit: driver code elsewhere likely includes this header together with address-definition headers and AMD register access helpers. This file alone does not define register addresses, types, accessor macros, or sequencing; it only supplies field metadata needed for safe read-modify-write operations.

Integration role: these constants are ABI/hardware-interface relevant. They encode exact bit layouts expected by the AMDGPU DRM display/PHY code when programming low-level DPCS registers. The repeated `LANE2`, `LANE3`, and `LANEX` blocks suggest generated per-lane register maps plus a generic lane-X form for code that indexes lanes.

Risks:

- Manual edits are high risk because an incorrect shift/mask silently writes the wrong hardware bits.
- Many registers contain reserved fields; callers must preserve them during writes.
- Several fields are override enables paired with override values, so setting only the value or only the enable bit may have no effect or force unintended PHY behavior.
- The chunk begins and ends mid-file; the first visible line is a tail fragment, and the final symbol is truncated at `DPCSSYS_CR4_SUPX_DIG_RTUNE_TXUP_S`, so this is not enough to validate file completeness or include guards.
- Names such as `TRESH`, `SIGDEF`, and `fiter` appear typo-like but are part of generated hardware naming; changing them would break consumers.

Study notes: treat this as generated register documentation in macro form. To understand use sites, search for specific field names like `FAST_RX_SIGDET_CAL_MASK`, `MPLLA_MPLL_PWR_CTL_STAT__MPLL_LOCK_MASK`, or `RX_ADPT_DFE_TAP1` in driver code. When reading call sites, check whether helpers apply `(value << SHIFT) & MASK` and whether writes preserve reserved bits.
