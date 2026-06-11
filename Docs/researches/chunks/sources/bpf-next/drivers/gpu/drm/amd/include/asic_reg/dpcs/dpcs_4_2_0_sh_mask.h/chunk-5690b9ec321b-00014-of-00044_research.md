## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU DisplayPort/PHY register bitfield header. It defines `#define` constants for register field shifts and masks under the `DPCSSYS_CR1_*` namespace, using paired `__FIELD__SHIFT` and `__FIELD_MASK` macros. The visible portion covers the tail of lane 2 analog RX/TX definitions, extensive lane 3 digital/analog/power/statistics definitions, common RAWCMN PLL/power/reference-tuning fields, and the beginning of RAWLANE0 PCS/FSM fields.

Important symbol groups:

- `DPCSSYS_CR1_LANE2_*`: lane 2 analog status, RX termination, MPHY/signal-detect overrides, TX DCC DAC controls, TX power/clock/ATB/misc controls, and RX clock/CDR/slicer/power/calibration/ATB fields.
- `DPCSSYS_CR1_LANE3_DIG_ASIC_*`: lane 3 ASIC-side override/input/output fields for TX/RX control, loopback, reset, power state, rate, width, data enable, MPLL selection, async drive, HDMI mode, FIFO, MPHY mode, and acknowledge/result signals.
- `DPCSSYS_CR1_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-state programming for `P0`, `P0S`, `P1`, `P2`, power-up timing, DCC bank/DAC programming, and clock alignment.
- `DPCSSYS_CR1_LANE3_DIG_RX_STAT_*`: lane 3 RX statistic/sample counter controls, pattern match configuration, masks, counters, clock control, stop/start bits, and validity handling.
- `DPCSSYS_CR1_LANE3_DIG_ANA_*` and `DPCSSYS_CR1_LANE3_ANA_*`: lane 3 digital-to-analog override outputs plus analog TX power, clocks, termination, DCC, equalization, status, ATB, and misc controls.
- `DPCSSYS_CR1_RAWCMN_DIG_*`: common PHY controls including functional reset, MPLLA/MPLLB clock divider and SSC overrides, bandwidth overrides, PLL state control, firmware/id codes, SRAM initialization, OCLA, supply analog overrides, power-gate overrides, resource handshake, reference range, and RTUNE values for lanes 0 through 7.
- `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_*`: RAW lane 0 PCS transmit/receive override and PCS interface fields, adaptation status/FOM, TX cursor direction outputs, lane number, ATE overrides, term control, EQ overrides, and RX phase calibration.
- `DPCSSYS_CR1_RAWLANE0_DIG_FSM_*`: FSM override, status monitor, memory address monitor, and fast-path calibration/adaptation enable bits. The chunk ends mid-definition at `DPCSSYS_CR1_RAWLANE0_DIG_FSM_FAST_TX_RXDET__FAST_T`, so the final macro is incomplete in this view.

Dependencies are purely C preprocessor-level: this file provides constants consumed by AMDGPU register access code elsewhere. It does not include functions, structs, or executable logic in the visible chunk. Integration depends on matching register address headers and register read/write helpers that apply these masks and shifts to hardware values.

Risks are typical for hardware register headers: any incorrect shift/mask silently corrupts adjacent fields; reserved bits must be preserved by callers; many fields are 16-bit-wide register layouts despite using `L` constants; and override-enable/value bit pairs must be programmed consistently. The repeated lane patterns reduce conceptual complexity but increase copy/paste or generator drift risk, especially where lane 2, lane 3, RAWCMN, and RAWLANE0 naming conventions differ.

Study notes: read each macro name as `REGISTER__FIELD_SHIFT` or `REGISTER__FIELD_MASK`. Multi-bit fields are identifiable by masks wider than one bit, such as `RATE_MASK`, `WIDTH_MASK`, `TX_MAIN_CURSOR_MASK`, `TX_POST_CURSOR_MASK`, `VCO_LD_VAL_MASK`, and RTUNE masks. Single-bit control/ack fields usually have masks like `0x00000001L`, `0x00000002L`, etc. For actual behavior, this header must be studied alongside the corresponding register address header and the driver code that sequences PHY power, PLL, training, equalization, and calibration writes.
