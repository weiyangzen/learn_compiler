## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.2 DisplayPort/PHY control registers. It defines only C preprocessor constants: `__SHIFT` values and corresponding `__MASK` values for hardware register fields. The visible region starts mid-definition around CR4 lane 2 analog RX calibration/ATB fields, then covers extensive CR4 lane 3 digital/analog TX/RX controls, common RAWCMN PLL/power/tuning controls, and RAWLANE0 PCS/PMA/FSM/IRQ/TX/RX control fields before truncating at `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_RX...`.

Important symbol groups include:
- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: ASIC-side lane/TX/RX override and status bitfields, including request/ack, loopback, reset, data enable, pstate/rate/width, MPLL selection, async drive, and RX adaptation status.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: TX power-state configuration for `P0`, `P0S`, `P1`, `P2`, plus power-up timing, DCC DAC controls, and clock alignment/LBERT/stat collection fields.
- `DPCSSYS_CR4_LANE3_DIG_ANA_*` and `DPCSSYS_CR4_LANE3_ANA_TX_*`: digital-to-analog TX override/status, equalization, termination code, DCC calibration, ATB measurement, alternate bus, loopback, clock, and miscellaneous analog tuning fields.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: common raw PHY controls for function reset, MPLLA/MPLLB override, SSC/Frac-N controls, common power gating, SRAM init/bootstrap, RTUNE values for RX/TXDN/TXUP lanes 0-7, reference range, firmware/PCS ID codes, and AON/common supervisor controls.
- `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_*`: lane 0 PCS transfer interface controls for TX/RX override inputs, PCS inputs/outputs, adaptation FOM/ack, EQ override, term control, ATE override, and lane numbering.
- `DPCSSYS_CR4_RAWLANE0_DIG_FSM_*`: firmware/FSM debug and fast-calibration flags, jump/override control, memory address monitor, status monitor, lock bits, DCC flags/status, and calibration status bits.
- `DPCSSYS_CR4_RAWLANE0_DIG_IRQ_CTL_*`: single-bit IRQ status/clear registers and mask registers for RX/TX reset/request/rate/pstate/adaptation, PH2 calibration, loopback, lane mode, and DCC on-demand IRQs.
- `DPCSSYS_CR4_RAWLANE0_DIG_PMA_XF_*`: PMA-side override bridges for lane MPLL enable, supervisor state, TX/RX reset/request/data enable, loopback, MPHY PWM/async controls, RTUNE request/ack, and RX adaptation phase adjustment.
- `DPCSSYS_CR4_RAWLANE0_DIG_TX_CTL_*`: TX FSM/clock/OCLA controls visible near the end.

The constants are intended to be consumed by AMD display/PHY driver code through register read-modify-write helpers. Each field name encodes register block, lane, register, and field. Most registers are 16-bit logical fields represented with `0x0000....L` masks, but stored as C integer macros. There are no functions, types, includes, or executable logic in this chunk.

Key risks are typical for hardware register headers: an incorrect mask/shift pair can silently program the wrong bit, reserved bits must be preserved during writes, and override-enable fields often need to be paired with their override-value fields. Several related values are split across registers, such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, `TX_VBOOST_DIS_TIME_12_0` plus bit 13, and TX EQ/termination fields spanning multiple registers. The visible content also includes spelling quirks like `SHIFT_MASTER_LANE_ORVD_EN`, which consumers must reference exactly.

Study notes: read these macros as an ABI contract with the GPU register map, not as ordinary application configuration. The useful pattern is `FIELD_MASK` plus `FIELD_SHIFT`, where the field value should be shifted into place and masked before writing. The block naming separates lane-specific CR4 controls, common raw PHY controls, lane 0 PCS/PMA bridge controls, FSM/debug controls, and IRQ controls. Since this is a partial chunk, register address definitions and actual call sites are not visible here.
