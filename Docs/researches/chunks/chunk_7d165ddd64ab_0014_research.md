# Chunk Research: chunk_7d165ddd64ab_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 31732-34173

## Scope

This chunk is a generated AMD DPCS 3.1.4 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register and address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct MMIO accesses in this range.

The visible API surface is the generated macro namespace for DPCS indirect register fields. Consumers pair these `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros with matching `ix...` register-offset macros from `dpcs_3_1_4_offset.h` and with AMDGPU display register helpers. The only direct include found in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.

This range contains 2,143 `#define` lines, 297 comment lines, and 2 blank lines. It starts inside `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, after one field shift from that register, and ends at `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_4`.

## APIs And Register Blocks

### CR1 lane TX power, DCC, clock alignment, and LBERT

Lines 31732-31805 finish the tail of TX power-up timing and define TX-side lane controls:

- `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3` through `_5`: TX VCM hold, VBOOST disable, RX-detect, reset, serial-enable, and fast RX-detect timing fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_DCC_CR_BANK_ADDR`, `_DATA`, `_DCC_DAC_CTRL`, `_DCC_DAC_RANGE`, `_DCC_DAC_SEL`, `_DCC_DAC_ACK`, and `_DCC_DAC_ADDR`: DCC/DAC indirect address, data, selector, request, update, bin-hot, and acknowledge fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_CLK_ALIGN_TX_CTL_0`: 16b/20b two-UI shift counts and FIFO bypass.
- `DPCSSYS_CR1_LANEX_DIG_TX_LBERT_CTL`: TX link BERT mode, error trigger, and pattern fields.

These macros expose TX lane bring-up timing, DCC calibration access, TX clock alignment, and test-pattern controls. The first field of `TX_PWRUP_TIME_3` is outside the requested range.

### CR1 lane RX power, VCO calibration, CDR, DPLL, and adaptation

Lines 31806-32564 cover RX-side digital control and status:

- `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, and `P2`: repeated RX power-state bit layouts for analog AFE, clock regulator, analog clock, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable fields.
- `RX_PWRCTL_RX_PWRUP_TIME_1` through `_3`: RX AFE, VREG, clock, fast-start, rate, CDR, deserializer enable/disable timing fields.
- `RX_VCOCAL_RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` through `_1`, and `RX_VCO_STAT_0` through `_2`: VCO calibration control, startup/update/settle timing, count/status, high/low-frequency indication, tune values, and calibration-done flags.
- `RX_RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, and `RX_LBERT_ERR`: alignment mask, RX BERT mode/compare controls, error counters, and error pattern windows.
- `RX_CDR_CDR_CTL_0` through `_4` and `RX_CDR_STAT`: CDR frequency load, fractional frequency, update, enable, lock, calibration, and control fields.
- `RX_DPLL_FREQ` and `RX_DPLL_FREQ_BOUND_0/_1`: DPLL frequency and bound thresholds.
- `RX_ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, and status registers: adaptation-mode settings for ATT, VGA, CTLE, DFE taps, IQ/phase workarounds, continuous adaptation, polarity, reset, acknowledge, and adaptation step/status values.
- DFE/slicer/DAC support registers such as `DFE_DATA_EVEN_VDAC_OFST`, `DFE_DATA_ODD_VDAC_OFST`, `RX_SLICER_CTRL_EVEN/ODD`, `DFE_ERROR_*`, `ERROR_SLICER_LEVEL`, `ADPT_RESET`, and `DAC_CTRL_SEL_*`.

The repeated RX power-state definitions form a compile-time contract for software selecting or inspecting lane power states; the adaptation and calibration fields expose low-level receiver tuning knobs and status.

### CR1 lane RX statistics and MPHY controls

Lines 32565-32904 define RX statistic comparators, counters, and MPHY low-speed control:

- `RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `_5`, `STAT_CTL0` through `_2`, `SMPL_CNT1`, `STAT_CNT_0` through `_6`, `CAL_COMP_CLK_CTL`, and `STAT_STOP`: data masks, match values, statistic modes, sample count, clock control, stop control, and multi-word statistic counters.
- `MPHY_RX_PWM_CTL`, `MPHY_RX_TERM_LS_CTL`, and `MPHY_RX_ANA_PWM_CLK_STABLE_CNT`: MPHY RX PWM, low-speed termination, and analog PWM clock-stability fields.

These definitions are status/instrumentation oriented. The header does not define how samples are armed, when counters latch, or whether stop bits are edge-sensitive.

### CR1 lane analog TX/RX override and measurement registers

Lines 32905-33349 expose digital-to-analog override outputs and analog lane fields:

- `DIG_ANA_TX_OVRD_OUT`, `ANA_TX_TERM_CODE_OVRD_OUT`, `ANA_TX_TERM_CODE_CLK_OVRD_OUT`, `ANA_TX_EQ_OVRD_OUT_0` through `_5`, and `ANA_TX_DCC_DAC_OVRD_OUT*`: TX enable, VBOOST, common-mode, reset, electrical-idle, impedance, EQ, de-emphasis, termination, DCC DAC, and related override fields.
- `DIG_ANA_RX_CTL_OVRD_OUT`, `ANA_RX_PWR_OVRD_OUT`, `ANA_RX_VCO_OVRD_OUT_0` through `_2`, `ANA_RX_CAL`, `ANA_RX_DAC_CTRL`, `ANA_RX_DAC_CTRL_OVRD`, `ANA_RX_DAC_CTRL_SEL`, `ANA_RX_AFE_*`, `ANA_RX_SCOPE`, `ANA_RX_SLICER_CTRL`, IQ/phase/sense/calibration registers, and `ANA_STATUS_0/_1`: RX analog power, CDR, VCO, calibration, attenuation, VGA, CTLE, slicer, phase, and live status fields.
- `LANEX_ANA_TX_*` and `LANEX_ANA_RX_*`: direct analog TX/RX measurement, power override, alternate bus, ATB, termination, miscellaneous TX, RX clock/CDR/deserializer/slicer/power/squelch/calibration, and measurement fields.

These macros are especially hardware-sensitive because many fields represent override values and override-enable bits for analog PHY behavior.

### CR1 raw lane PCS/PMA crossbar, FSM, IRQ, TX/RX control

Lines 33350-34038 cover the raw-lane digital PCS/PMA interface and lane controller:

- `RAWLANEX_DIG_PCS_XF_TX_*` and `RX_*`: PCS TX/RX override inputs/outputs, PCS sideband inputs/outputs, data enable, loopback, async data, reset, pstate, rate, valid, electrical-idle, loss-of-signal, LFPS, adaptation request, CDR lock, off-cancel, and FOM/direction fields.
- `RAWLANEX_DIG_PCS_XF_LANE_NUMBER`, reserved registers, ATE override registers, RX EQ delta/IQ overrides, TX/RX termination control, RX phase-2 calibration, and master MPLL loop controls.
- `RAWLANEX_DIG_FSM_*`: FSM override, memory/status monitors, fast startup/adaptation/calibration bypass controls, fast TX/RX events, common calibration status, continuous adaptation/calibration status, flags, CR lock, TX DCC flags/status, OCLA controls, EQ update flag, RCAL status, and RX IQ phase offset.
- `RAWLANEX_DIG_IRQ_CTL_*`: reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/loopback/DCC/TX IRQ status, clear, and mask registers.
- `RAWLANEX_DIG_PMA_XF_*`: lane, supervisor, TX, RX, MPHY, RTUNE, and RX adaptation PMA override/input/output fields.
- `RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, DCC continuous status, LOS mask, RX data enable override, off-cancel/adaptation continuous status, and OCLA fields.

This part of the chunk defines the bit-level API for PCS/PMA lane exchange, internal state-machine diagnostics, and lane-level interrupt status/masking.

### CR2 supervisor refclock and MPLLA start

Lines 34040-34173 switch to `// addressBlock: dpcssys_cr2_rdpcstxcrind` and begin supervisor/common-clock controls:

- `DPCSSYS_CR2_SUP_DIG_IDCODE_LO` and `_HI` appear as comments only; no shifts or masks are emitted in this range.
- `REFCLK_OVRD_IN`: reference clock enable, pad selection, reference-clock range, bandgap enable, HDMI mode, and supervisor pre-high-power override fields.
- `MPLLA_DIV_CLK_OVRD_IN`, `MPLLA_HDMI_CLK_OVRD_IN`, `MPLLB_DIV_CLK_OVRD_IN`, and `MPLLB_HDMI_CLK_OVRD_IN`: MPLL A/B divider clock enable, multiplier, HDMI pixel/divider values, and override enable fields.
- `MPLLA_OVRD_IN_0` through `_2`: MPLLA enable, DIV5 clock, TX clock divider, override enable, V2I, standby, VCO frequency, force calibration, fractional-N enable, clock-sync override, SSC, PMIX, word-div2, and fractional config update fields.
- `MPLLA_SSC_PEAK_1/_2` and `MPLLA_SSC_STEPSIZE_1/_2`: split spread-spectrum peak and step-size fields.
- `MPLLA_OVRD_IN_3` and `_4`: fractional-N quotient and remainder fields.

The CR2 block continues immediately after this chunk with `MPLLA_OVRD_IN_5` and charge-pump/MPLLB fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by AMDGPU display code that includes this header, combines these masks and shifts with DPCS offset macros, and performs register reads/writes through helper layers.

The implicit hardware flows represented by field names include:

- TX lane power-up: program VCM/VBOOST/RX-detect/reset/serial-enable timings, optionally access DCC DAC banks, then align TX clocks or run TX LBERT tests.
- RX lane power-up and calibration: choose RX power-state fields, enable AFE/VREG/clock/deserializer/CDR/VCO controls, program startup/calibration timings, and read VCO/CDR/DPLL lock or frequency status.
- RX adaptation: configure ATT/VGA/CTLE/DFE adaptation modes, issue resets or overrides, and inspect status/tap/slicer/DAC fields.
- RX statistics: set data masks and match/statistic controls, run sample counters, and stop/read multi-word statistic results.
- Analog override/measurement: drive or inspect TX/RX analog override fields, termination codes, EQ values, calibration controls, and analog status.
- Raw lane PCS/PMA/FSM/IRQ handling: override PCS/PMA signals, monitor FSM states, clear or mask lane interrupts, and read fast-calibration/adaptation status.
- Supervisor PLL setup: select refclock behavior, MPLL divider/HDMI modes, MPLLA fractional/SSC parameters, and related override bits.

Ordering rules, polling loops, write-one-to-clear behavior, reset timing, and analog safety constraints are not encoded in this generated header.

## State

This chunk defines immutable compile-time constants. Runtime state represented by the constants includes:

- Configuration state: TX/RX power timings, power-state enables, DCC DAC controls, clock alignment, BERT modes, CDR/DPLL bounds, adaptation modes, statistic match/mask controls, analog override values, PCS/PMA override enables, IRQ masks, refclock settings, and MPLLA/MPLLB divider or fractional settings.
- Live status state: VCO calibration status, CDR lock/status, LBERT errors, DPLL frequency, adaptation/DFE/slicer status, statistic counters, analog status, PCS/PMA sideband state, FSM monitors, DCC status, continuous adaptation/off-cancel status, and MPLL-related status carried in adjacent supervisor registers.
- Interrupt/clear state: lane RX reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/loopback IRQ status, corresponding clear fields, DCC on-demand IRQ, TX reset/request IRQ status, and IRQ mask fields.
- Data/value windows: DCC bank address/data, statistic counters, analog measurement/ATB fields, TX/RX EQ and termination values, VCO/DPLL frequency values, adaptation DAC/slicer values, and MPLLA fractional/SSC split fields.

The macros are untyped preprocessor constants with `L`-suffixed hexadecimal masks. Callers must use a register access type wide enough for the target register and must pair each field with the correct register and ASIC generation.

## Dependencies

- Depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` for matching indirect register addresses such as `ixDPCSSYS_CR1_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0` and `ixDPCSSYS_CR2_SUP_DIG_REFCLK_OVRD_IN`.
- Depends on AMDGPU display register-helper conventions that paste or otherwise associate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names with register access code.
- Depends on `dcn314_resource.c` and related DCN 3.1.4 display initialization/resource code to include the DPCS offset and mask headers. No direct text references to the specific field macros in this chunk were found under `display/`, suggesting use is indirect, generated, table-driven, or reserved for future hardware paths.
- Depends on hardware register specifications for DPCS 3.1.4. This file should be treated as generated hardware-description data rather than hand-maintained logic.
- Depends on adjacent chunks for complete boundary registers and for the rest of the CR2 supervisor MPLL block.

## Risks

- Boundary registers are incomplete in this chunk. `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3__TX_VCM_HOLD_TIME_17_15__SHIFT` is just before line 31732, while `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5` begins immediately after line 34173.
- Generated field names include many `RESERVED_*` and override-enable fields. Writing reserved bits or enabling analog overrides with incorrect values can alter PHY behavior even though the code compiles cleanly.
- The chunk mixes multiple conceptual domains: TX/RX power timing, analog calibration, PCS/PMA sideband, FSM/IRQ, and supervisor PLL controls. Misusing a mask with the wrong indirect address can silently target unrelated hardware fields.
- Several fields are status, clear, request, reset, update, or acknowledge bits. Their side effects and write semantics are not visible from the mask names.
- RX adaptation, CDR/DPLL, VCO calibration, DCC DAC, and MPLL fractional/SSC fields are timing- and analog-sensitive. Incorrect programming may cause intermittent link training, display PHY, HDMI/DP clocking, or resume failures rather than deterministic software errors.
- Similar DPCS versions have same-named registers with different widths or masks. For example, later `dpcs_4_2_3_sh_mask.h` shifts `REF_CLK_RANGE_OVRD_EN` differently, so cross-generation reuse of these constants is unsafe.
- Full-width and high-bit masks such as `0xFFFFL` and `0x8000L` assume correct unsigned-style bit handling in callers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3` is outside this chunk at line 31731, and earlier TX power-up timing registers `_1` and `_2` are immediately above the requested range.
- The CR1 address-block declaration for this lane block appears before this chunk; this range only shows the later continuation and the transition to CR2.
- The CR2 supervisor block continues after line 34173 with `DPCSSYS_CR2_SUP_DIG_MPLLA_OVRD_IN_5`, MPLLA charge-pump/gear-shift fields, and MPLLB controls.
- Exact users, sequencing, delays, side effects, and initialization policy for the TX/RX lane, PCS/PMA, IRQ, and MPLL fields must be resolved in the display resource/link/PHY code that consumes these generated macros.
