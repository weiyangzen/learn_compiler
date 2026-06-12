# Chunk Research: chunk_e514c20877ff_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 36449-38938

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift/mask header segment. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. It defines no functions, structs, enums, storage, runtime branches, loops, or direct MMIO operations.

The range starts at the beginning of `DPCSSYS_CR1_RAWAONLANE1_DIG_RX_ADPT_CTLE`, completes the remaining visible RAWAON lane 1 digital adaptation/control/status block, includes complete repeated RAWAON lane 2, lane 3, and lane X digital blocks, then enters the shared `DPCSSYS_CR1_SUPX` support block. It ends at `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB1__RESERVED_15_8_MASK`.

Major visible areas:

- `DPCSSYS_CR1_RAWAONLANE1_DIG_*`: tail of the always-on lane 1 receiver adaptation, DFE, slicer, calibration, fast flag, signal-detect, DCC, firmware, and transceiver-mode fields.
- `DPCSSYS_CR1_RAWAONLANE[2-3]_DIG_*`: full repeated always-on receiver lane blocks for lanes 2 and 3.
- `DPCSSYS_CR1_RAWAONLANEX_DIG_*`: a lane-X/generic copy of the same always-on receiver lane block.
- `DPCSSYS_CR1_SUPX_DIG_*`: support/shared digital ID, reference-clock, MPLLA/MPLLB override, spread-spectrum, charge-pump, prescaler, level, debug, and ASIC input fields.
- `DPCSSYS_CR1_SUPX_ANA_*`: support/shared analog prescaler, RTUNE, bandgap, power/measurement, MPLLA miscellaneous, override, and analog test-bus fields through `MPLLA_ATB1`.

## APIs And Macro Surface

The public API surface is macro-only. Each field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching DPCS 4.2.3 register offset/address definitions and AMDGPU register helpers to compose, update, or extract register fields.

Visible RAWAON lane macro families include:

- Receiver adaptation result fields: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, and `RX_ADAPT_DONE`.
- AFE/DFE offset and reference fields: attenuation and CTLE IDAC offsets, DFE summer/phase/data/bypass/error VDAC offsets, even/odd DFE reference levels, RX phase-adjust linear/map fields, and IQ phase adjustment.
- Calibration and status fields: `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, `MPLLA_COARSE_TUNE`, `MPLLB_COARSE_TUNE`, `RX_DCC_CAL_*`, `TX_DCC_*`, `CAL_IOFF_CODE`, `CAL_ICONST_CODE`, `CAL_VREFGEN_CODE`, `RX_VREFGEN_EN`, `STATS`, and `MPLL_BG_CTL`.
- Fast-path flags: `FAST_FLAGS` for startup/adaptation/AFE/DFE/bypass/reference/IQ/SUP/TX/RX/VCO fast phases, and `FAST_FLAGS_2` for continuous calibration/adaptation, DCC, VPHUD, VREF, RTUNE skip, and signal-detect calibration.
- Override and input/status controls: `TXRX_OVRD_IN`, `RX_OVRD_OUT_1` through `RX_OVRD_OUT_3`, `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, `LANE_XCVR_MODE_OVRD_IN`, `LANE_XCVR_MODE_IN`, `RX_LOS_MASK_CTL`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, `RX_SIGDET_HF_CODE`, `RX_SIGDET_LF_CODE`, `RX_SIGDET_CONFIG`, and `TX_DCC_CONFIG`.
- Firmware configuration hooks: `FW_MM_CONFIG`, `FW_ADPT_CONFIG`, and `FW_CALIB_CONFIG`.

Visible `SUPX_DIG` macro families include:

- Identification and reference-clock controls: `IDCODE_LO`, `IDCODE_HI`, `REFCLK_OVRD_IN`, and shared `ASIC_IN` fields such as `PHY_RESET`, `REF_CLK_EN`, `REF_USE_PAD`, `RTUNE_REQ`, `RTUNE_ACK`, `MPLLA_STATE`, and `MPLLB_STATE`.
- MPLLA/MPLLB override and ASIC input surfaces: enable, div5 clock, TX clock divide, V2I, standby, VCO frequency, calibration force, fractional-N enable, multiplier, spread-spectrum enable/up-spread/PMIX/word-div2/config update/clock sync, SSC peak, SSC step size, and charge-pump proportional/integral fields.
- Divided and HDMI clock controls: `MPLLA_DIV_CLK_*`, `MPLLA_HDMI_CLK_*`, `MPLLB_DIV_CLK_*`, and `MPLLB_HDMI_CLK_*`.
- Support, prescaler, and level controls: `SUP_OVRD_IN`, `SUP_OVRD_OUT`, `PRESCALER_OVRD_IN`, `LVL_OVRD_IN`, `LVL_ASIC_IN`, and `BANDGAP_ASIC_IN`.
- Debug and analog-facing controls: `DEBUG`, `SUPX_ANA_PRESCALER_CTRL`, `SUPX_ANA_RTUNE_CTRL`, `SUPX_ANA_BG1`, `BG2`, `BG3`, `SUPX_ANA_SWITCH_PWR_MEAS`, `SUPX_ANA_MPLLA_MISC1`, `MPLLA_MISC2`, `MPLLA_OVRD`, and `MPLLA_ATB1`.

## Control Flow

There is no executable control flow in this chunk. The constants are compile-time metadata used by external driver code to implement hardware control flow through register reads, writes, read-modify-writes, polling loops, and interrupt/debug paths.

The implied hardware programming flows visible from field names are:

- Per-lane RX adaptation and calibration flows read or program attenuation, VGA, CTLE, DFE tap, slicer, phase, FOM, IQ, VREF, DCC, and signal-detect fields while bringing up or maintaining a display PHY lane.
- Fast flag registers summarize lane calibration/adaptation milestones and can support shortened or bypassed training/calibration sequences in external code.
- Override registers expose force/value pairs for RX/TX disable, signal-detect output, PMA signal-detect/VREF/termination/squelch controls, lane transceiver mode, and MPLL enable/disable, allowing debug, firmware, or sequencing code to override hardware-generated values.
- Common calibration status registers expose MPLL and RCAL init/done state, suggesting consumers may poll completion before enabling dependent lane behavior.
- `SUPX_DIG` PLL and reference-clock fields support shared PHY setup: reference clock selection, MPLLA/MPLLB configuration, spread-spectrum programming, charge-pump tuning, divided/HDMI clock setup, support-level overrides, RTUNE handshakes, and PHY reset/test states.
- `SUPX_ANA` fields expose analog debug and measurement controls for prescaler, bandgap, RTUNE, MPLLA override/reset/calibration, and analog test-bus selection.

Actual ordering, delays, access types, reset values, and error handling are not encoded here and must come from driver consumers or hardware register documentation.

## State Represented

The chunk models hardware register state at bit-field granularity:

- Lane receiver equalization/adaptation state: AFE offsets, DFE tap values, CTLE boost/pole values, slicer controls, IQ adaptation, FOM, adaptation done, and per-lane phase-adjust values.
- Lane calibration state: startup done, MPLL/RCAL init and done bits, DCC calibration codes, VREF generator controls, signal-detect calibration thresholds/codes, and fast/continuous calibration flags.
- Lane override state: RX/TX disable overrides, PMA squelch/VREF/termination/signal-detect override value and enable pairs, signal-detect output override, transceiver-mode override, and MPLLA/MPLLB disable controls.
- Firmware-facing state: memory-management, adaptation, and calibration configuration registers represented as raw values or small configuration fields.
- Shared support/PLL state: reference-clock selection, PHY reset and test bits, MPLLA/MPLLB enable/divider/multiplier/fractional-N/spread-spectrum/charge-pump configuration, HDMI/divided clock programming, RTUNE request/acknowledge, and level/bandgap controls.
- Analog/debug state: prescaler measurement and fast-start controls, RTUNE ATB/DAC/reference controls, bandgap reference selections, power measurement switch settings, MPLLA gear/filter/reset/calibration overrides, and analog test-bus measurement selection.
- Reserved state: many 16-bit registers include explicit `RESERVED_*` shift and mask definitions, typically covering unused high bits or gaps.

## Dependencies

This fragment depends only on the C preprocessor syntactically, but it is meaningful only within the broader generated AMD register ecosystem:

- Matching DPCS 4.2.3 offset/address headers are required to pair these field masks and shifts with actual MMIO registers.
- AMDGPU display and PHY code must use helper macros compatible with the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` convention.
- Correct behavior depends on the hardware register database or generator inputs that produced this header and the corresponding address definitions.
- Adjacent chunks are required to understand continuity around lane 1 before this range and the remaining analog support registers after this range.
- Hardware documentation or external consumers are required to determine read-only, write-only, write-one-to-clear, self-clearing, sticky, or ordinary read/write semantics.

No local include, type, function, or global-data dependency is introduced by this chunk itself.

## Risks

- This is generated register data. A single wrong shift or mask can compile cleanly while causing runtime MMIO writes to affect the wrong hardware bit or adjacent reserved fields.
- The chunk starts at `RAWAONLANE1_DIG_RX_ADPT_CTLE`; earlier lane 1 always-on fields are outside the range, so a standalone report cannot describe the full lane 1 block.
- The chunk ends at `SUPX_ANA_MPLLA_ATB1`; subsequent `SUPX_ANA` fields, likely including more MPLLA/MPLLB analog controls, are outside the range.
- RAWAON lane 2, lane 3, and lane X blocks are mechanically repeated. Copy/generator drift between lane instances would be hard to detect by compilation alone and could map a field to the wrong lane bit position.
- Names expose many debug, ATE-like, override, test, RTUNE, bandgap, and analog measurement controls with the same macro strength as operational fields. Incorrect production use could disrupt PHY bring-up, calibration, or link stability.
- Most masks in this chunk are 16-bit-shaped `L` constants. Consumers must use the intended register access width and preserve reserved bits during read-modify-write sequences.
- Field names do not encode numeric value meaning or valid ranges. Multi-bit fields such as CTLE boost/pole, DFE taps, VCO frequency, multipliers, SSC peak/step size, charge-pump settings, VREF controls, and analog reference selectors require external encoding tables.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of the `DPCSSYS_CR1_RAWAONLANE1_DIG_*` block before `RX_ADPT_CTLE`, including the early AFE/DFE/phase/adaptation registers that make lane 1 comparable with lanes 2, 3, and X.
- Previous chunk: needed to determine whether lane 1 has identical field layout to the full lane 2, lane 3, and lane X blocks visible here.
- Next chunk: needed for the continuation of `DPCSSYS_CR1_SUPX_ANA_*` after `MPLLA_ATB1`, especially any remaining MPLLA analog test, MPLLB analog, or shared analog support definitions.
- Offset/address header: needed to map these mask/shift names to MMIO addresses and to identify register spacing across RAWAON lanes and SUPX support blocks.
- Runtime AMDGPU consumers: needed to determine which fields are actively used, which are debug-only, which are polled, which are command/clear bits, and what sequencing protects PLL, RTUNE, calibration, and signal-detect updates.
