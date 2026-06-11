## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield mask/shift header. It defines C preprocessor constants for 16-bit register fields in the `C20_PHY_CR4` display PHY block, mainly for lane 0 TX/RX analog control/status and the beginning of lane 1 TX override fields. Each register field has paired `__SHIFT` and `MASK` macros used by driver code to pack, extract, or update hardware register fields without hard-coded bit positions.

Important visible symbol families:

- `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_*`: lane 0 TX analog interface fields for DCC calibration, equalization override/status, clock/power enables, loopback, VREG control, termination, ATB/debug muxes, and analog control registers `TX_ANA_CREG00` through `CREG05`.
- `C20_PHY_CR4_LANE0_DIG_ASIC_RX_*`: lane 0 RX ASIC-facing override, input, output, equalization, signal detect, VCO, and misc fields. Many fields follow the value plus `*_OVRD_EN` pattern.
- `C20_PHY_CR4_LANE0_DIG_RX_PWRCTL_*`: RX power-state definitions for `P0`, `P0S`, `P1`, `P2`, plus power-up timing, RX control, and RX power-state status.
- `C20_PHY_CR4_LANE0_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields, including calibration reset, continuous calibration enable, frequency tune values, FSM state, and final counter/status flags.
- `C20_PHY_CR4_LANE0_DIG_RX_CDR_*` and `RX_DPLL_*`: clock-data recovery and DPLL configuration/status fields, including phase/frequency update gains, SSC counters, bounds, and frequency values.
- `C20_PHY_CR4_LANE0_DIG_RX_ADPTCTL_*`: RX adaptation control, thresholds, reset bits, DFE/CTLE/VGA/ATT status, slicer/DCC offsets, SSM search configuration, and statistic/match counter controls.
- `C20_PHY_CR4_LANE0_DIG_ANA_XF_RX_*`: RX analog interface override/status/calibration fields for power, AFE, VCO, signal detect, DAC control, loopback, IQ correction, term code, and analog `RX_ANA_CREG00` through `CREG11`.
- `C20_PHY_CR4_LANE1_DIG_ASIC_*`: start of lane 1 ASIC lane/TX override definitions; the chunk ends mid-definition at `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_3__TX_POST_CURSOR_MASK`.

Dependencies are implicit: this header supplies numeric constants to AMDGPU/DCN code that performs MMIO or indirect PHY register access. The macros themselves depend only on the C preprocessor and are likely included alongside address-definition headers and register access helpers elsewhere in the AMD DRM driver.

Integration role: this is ABI/hardware-contract source, not algorithmic code. The exact masks and shifts encode the register layout expected by DCN 3.2 hardware. Driver call sites can use these macros to manipulate bitfields for link training, PHY calibration, power sequencing, RX adaptation, loopback/debug, and status polling.

Risks:

- Values are hardware-sensitive; a single wrong shift or mask can silently program the wrong PHY bit.
- Reserved masks are present but should generally not be written as active fields unless the surrounding access pattern preserves register contents.
- Many controls have self-clearing bits and `SELF_CLEAR_DISABLE` fields, so polling/write sequencing matters in consuming code.
- Several fields are split across registers, such as multi-word leg pull enables, sample counters, pattern masks, and VCO/load values; call sites must combine them consistently.
- The visible chunk contains likely generated quirks/typos such as `NUN_BIN_STEPS` and `RX_P0_ANA_BLEEDER_EN` inside the `P2` register name. These may match upstream/generated names, but consumers should avoid “fixing” names without checking all users.
- The chunk begins and ends mid-file, so include guards, surrounding register address definitions, and the completed lane 1 macros are not visible here.

Study notes: treat this file as a register map. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; values are mostly 16-bit masks with `L` suffix. For understanding behavior, group fields by subsystem: TX analog, RX ASIC overrides, RX power control, VCO/CDR/DPLL calibration, RX adaptation, RX statistics, and analog front-end debug/calibration.
