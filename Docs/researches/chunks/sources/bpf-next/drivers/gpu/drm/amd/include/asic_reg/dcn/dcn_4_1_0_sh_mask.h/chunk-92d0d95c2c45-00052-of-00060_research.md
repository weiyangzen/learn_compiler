## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for 16-bit fields used by display/PHY register programming, not executable logic. The visible range covers the tail of `DPCSSYS_CR2_RAWLANEX_*` lane control fields, then starts `addressBlock: dpcssys_cr3_rdpcstxcrind` with CR3 supervisor, analog, MPLL, RTUNE, and lane0 TX/RX override/power-control fields.

Important symbol groups:
- `DPCSSYS_CR2_RAWLANEX_DIG_FSM_*`: fast RX/TX calibration flags, common calibration status, CR lock, TX DCC status, OCLA debug enables, and IQ phase offset fields.
- `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_*`: individual IRQ status/clear/mask bits for RX/TX reset/req/rate/pstate/adapt, lane transceiver mode, phase-2 calibration, loopback, and DCC on-demand IRQs.
- `DPCSSYS_CR2_RAWLANEX_DIG_PMA_XF_*` and `PCS_XF_*`: PMA/PCS override inputs/outputs, TX/RX request/reset/data enables, loopback controls, MPLL state overrides, MPHY/PWM/termination controls, ATE override fields, and VCO/reference load override fields.
- `DPCSSYS_CR3_SUP_DIG_*`: supervisor digital control/status for ID codes, refclk override, MPLLA/MPLLB divider and HDMI clocks, MPLL override inputs, SSC peak/stepsize, fractional-N fields, charge-pump fields, ASIC input mirrors, PMA version, RTUNE config/status/set/stat fields, and analog override outputs.
- `DPCSSYS_CR3_SUP_ANA_*`: analog prescaler, RTUNE, bandgap, VREF, MPLLAB controls, MPLL override/control/ATB/VREG/PLL fields.
- `DPCSSYS_CR3_LANE0_DIG_ASIC_*` and `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_*`: lane0 ASIC override and live input/output fields for TX/RX request, pstate, rate, width, cursor/pre/post settings, HDMI mode, reset, boost, DCC bypass, lane master/clock-shift signals, and TX P-state P0 power controls.

Dependencies and integration role:
- These macros are intended for low-level register access code that composes/extracts register bitfields using `MASK` and `SHIFT` pairs.
- The file likely pairs with an address-definition header that supplies register offsets; this chunk only contains field positions and masks.
- All visible masks are `0x....L` constants and mostly describe 16-bit register fields, including reserved regions that callers should preserve or avoid modifying.
- Naming encodes hardware block, register, and field: `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK`.

Risks:
- This is hardware ABI material: changing names, masks, shifts, or reserved-bit definitions can silently break register programming.
- Reserved masks are explicitly present; write paths must avoid clobbering reserved bits unless hardware documentation requires it.
- Many fields are paired value/override-enable bits, for example `*_OVRD_VAL` plus `*_OVRD_EN`; setting only one side may have no effect or force invalid PHY behavior.
- Several fields control clocks, PLLs, resets, calibration, loopback, and power states; misuse can affect link bring-up, display output, or PHY stability.
- Apparent spelling quirks such as `SHIFT_MASTER_LANE_ORVD_EN` and `RC_FITER` should be treated as generated ABI names, not cleaned up casually.

Study notes:
- Read this file as a register map, not as algorithmic source.
- Group fields by prefix before studying: `SUP_DIG`, `SUP_ANA`, `LANE0_DIG`, `PMA_XF`, `PCS_XF`, `IRQ_CTL`, and `MPLL_PWR_CTL`.
- For each register, verify that masks align with shifts and field width before using them in read-modify-write helpers.
- When tracing behavior, search for the exact macro name in driver code to see whether it is used for initialization, interrupt handling, link training, debug, or test/ATE paths.
