# Chunk Research: chunk_bd4d6fcd1c1d_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 38172-40610

## Scope

This chunk is part of AMD DPCS 4.2.2's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for 16-bit DPCS fields. There are no functions, structs, variables, runtime branches, loops, or direct register reads/writes in this range.

The practical API surface is a macro namespace consumed by AMDGPU display/PHY code and register helper macros. The range starts in the tail of `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0`, covers the remaining RAWAON lane 1 digital lane masks, full RAWAON lane 2 and lane 3 digital masks, generic `RAWAONLANEX` lane masks, and then moves into `DPCSSYS_CR1_SUPX` supervisor/MPLL/prescaler/RTUNE masks. It ends inside `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`.

## APIs And Register Macro Surface

The RAWAON lane macro surface exposes per-lane digital PHY fields for lane-specific receivers, transmitters, calibration, and adaptation:

- Lane 1 tail, lines 38172-38481: adaptation control words `DIG_ADPT_CTL_1` through `7`, MPLL disable bits, fast continuous calibration flags, common calibration status, TX/RX disable overrides, RX loss-of-signal masking, signal-detect filter controls, RX statistics, RX PMA override outputs, signal-detect calibration/code fields, VREF and current calibration codes, RX/TX DCC controls, firmware configuration words, lane transceiver-mode override/input fields, RX signal-detect configuration, and TX DCC configuration.
- Lane 2, lines 38482-39007: a full repeated lane block including AFE/CTLE/DAC/DFE offset and reference-level fields, IQ/phase adjustment, MPLLA/MPLLB coarse tune, power-up status, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation-done status, fast startup/adaptation/calibration flags, slicer controls, common MPLL and RCAL status, raw adaptation control words, MPLL disable bits, PMA signal-detect/squelch/termination overrides, DCC calibration, firmware controls, and lane mode controls.
- Lane 3, lines 39008-39533: the same register-field families as lane 2, but prefixed `DPCSSYS_CR1_RAWAONLANE3_*`.
- Generic lane X, lines 39534-40059: a lane-index-independent version of the same RAWAON digital field families, prefixed `DPCSSYS_CR1_RAWAONLANEX_*`, likely used by code-generation tables or helpers that map multiple physical lanes through a common field layout.

The supervisor block begins at line 40060 and exposes shared clock/PLL/control fields:

- `SUPX_DIG_IDCODE_LO` and `_HI` expose 16-bit ID-code payload fields.
- `SUPX_DIG_REFCLK_OVRD_IN` covers reference clock enable/use-pad/range overrides, bandgap enable, HDMI-mode enable, and pre-high-power override bits.
- MPLLA/MPLLB divided-clock and HDMI-clock override inputs expose enable, multiplier/divider, and override-enable fields.
- `SUPX_DIG_MPLLA_OVRD_IN_0` through `_5` and the equivalent MPLLB registers expose PLL enable, div5 clock, TX clock divider, V2I, standby, VCO frequency, calibration force, fractional-N enable/update, SSC enable/up-spread, PMIX, word-div2, multiplier, SSC peak/stepsize split fields, and fractional-N quotient/remainder/denominator fields.
- `SUPX_DIG_MPLLA_CP_OVRD_IN`, `MPLLA_CP_GS_OVRD_IN`, and equivalent MPLLB charge-pump fields expose proportional/integral current values and override-enable bits.
- `SUPX_DIG_SUP_OVRD_IN`, `PRESCALER_OVRD_IN`, `SUP_OVRD_OUT`, and `LVL_OVRD_IN` expose RTUNE request/acknowledge, TX calibration code, alternate low-power reference clock selection, DCO range/fine-tune, MPLL reference dividers, clock-detect result/enable, MPLL state override bits, RX VREF, TX VBOOST, and RX VCO VREF selection.
- `SUPX_DIG_DEBUG` and `SUPX_DIG_*_ASIC_IN` blocks mirror non-override ASIC input state for MPLLA/MPLLB, divided/HDMI clock paths, top-level PHY/reset/refclk/test/RTUNE state, level controls, bandgap, and charge-pump settings.
- `SUPX_ANA_PRESCALER_CTRL` and the visible part of `SUPX_ANA_RTUNE_CTRL` expose analog prescaler ATB/measurement/fast-start/vreg/hysteresis fields and RTUNE ATB/DAC/chop/frcon/vreg-feedback fields.

## Control Flow

There is no executable control flow in this chunk. The only "flow" implied by the data is the hardware sequencing performed by external driver code that uses these masks and shifts:

- Lane bring-up code can use power-up, MPLL, VCO, adaptation, DFE, AFE, CTLE, DCC, RCAL, signal-detect, squelch, and TX/RX override fields to configure or poll each lane.
- Fast-path or simulation/debug code can use `DIG_FAST_FLAGS` and `DIG_FAST_FLAGS_2` fields to skip or accelerate startup, adaptation, AFE/DFE/bypass/reference/IQ/VCO/DCC/signal-detect calibration paths.
- Firmware-assisted calibration code can use `DIG_FW_MM_CONFIG`, `DIG_FW_ADPT_CONFIG`, and `DIG_FW_CALIB_CONFIG` to load opaque configuration words.
- Shared supervisor code can use the `SUPX` override fields to force reference clocks, HDMI/divided clock paths, MPLL A/B parameters, SSC/fractional-N values, charge-pump settings, prescaler/RTUNE behavior, and level controls.

Actual ordering, delays, polling loops, locking, and error recovery are not encoded here; they live in AMDGPU display/PHY implementation files that include this generated header.

## State

The chunk defines compile-time descriptions of hardware register state:

- Adaptation and equalization state: ATT, VGA, CTLE boost/pole, DFE tap1-5, DFE summer/phase/data/bypass/error offsets, reference levels, IQ/phase adjustment, slicer controls, adaptation done, and adaptation control words.
- Calibration state: startup/adaptation/AFE/DFE/bypass/reference/IQ/VCO/DCC/signal-detect fast flags, CMNCAL RCAL/MPLL init/done status, DCC calibration code fields, VREF/current calibration codes, coarse MPLL tune fields, and initial power-up done bits.
- Lane override and status state: TX/RX disable overrides, squelch and VREF/termination/signal-detect PMA override outputs, LOS mask count, signal-detect filters and thresholds, signal-detect output override/input bits, lane transceiver mode override/input, RX statistics, and MPLL disable bits.
- Shared PLL/reference state: reference clock source/range, bandgap, HDMI mode, MPLLA/MPLLB enable/divider/multiplier/VCO/calibration/fractional-N/SSC/charge-pump controls, divided/HDMI clock inputs, prescaler DCO and reference divider fields, and top-level ASIC input status such as reset, test, RTUNE, and MPLL state.
- Analog support state: prescaler analog test/measurement/fast-start/vreg/hysteresis bits and visible RTUNE analog test/DAC/chop/frcon/vreg feedback fields.

Most fields are 16-bit masks, commonly with reserved high-bit ranges such as `RESERVED_15_8`, `RESERVED_15_12`, or `RESERVED_15_14`. Consumers must preserve reserved bits according to the register access rules outside this header.

## Dependencies

This chunk depends only on the C preprocessor and the surrounding include guard from the full header, but the constants are meaningful only with matching generated DPCS 4.2.2 register address definitions and AMD register access helpers.

Key external dependencies include:

- The corresponding DPCS 4.2.2 offset/address header that defines the register addresses matching these mask/shift macro names.
- AMDGPU/DC register helper macros that combine a register address, field mask, and field shift to compose writes or extract reads.
- PHY/link training, DisplayPort/HDMI, firmware calibration, and DCN resource code that selects physical lanes and supervisor PLL instances.
- Hardware register specifications or generated register database inputs for access type, reset values, write-one-to-clear behavior, signedness of tuning fields, and lane-to-connector mapping.

The repeated `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` families indicate a shared generated layout across lanes. Code that abstracts over lanes must pair these masks with the correct per-lane register offsets from another chunk/header.

## Risks

- This is generated register metadata. A wrong shift or mask compiles cleanly but can program the wrong PHY bit, corrupt a neighboring field, or make calibration/status polling silently fail.
- The chunk starts mid-register: line 38172 is only the `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0__VAL_MASK`; the matching comment and shift are before this range.
- The chunk ends mid-register: `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL__RESERVED_15_8__SHIFT` is visible, but the matching reserved mask is not present in this chunk.
- Many tuning fields are named generically `data`; the mask width is visible, but signedness, encoding, units, legal values, and reset defaults are not.
- Status-like fields such as `*_DONE`, `*_INIT`, `*_ACK`, `*_RESULT`, and `*_STATE` are indistinguishable from writable controls at the preprocessor level. Consumers need the external register spec for read/write and clear semantics.
- The generic `RAWAONLANEX` namespace can be confused with concrete lane namespaces. Mixing generic masks with the wrong concrete register offset would preserve bit layout but target the wrong hardware lane.
- Repeated MPLLA/MPLLB fields make copy/paste or table-index errors plausible. A/B PLL controls share layout but affect different clock sources.
- Reserved fields are explicitly exposed as masks. External write paths should avoid treating reserved masks as writable features unless the hardware spec requires a full-register write pattern.

## Unresolved Cross-Chunk References

- Lines before 38172 contain the start of `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0` and earlier lane 1 register definitions; this chunk only sees the tail of that register group.
- Lines after 40610 contain the rest of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, including at least the reserved-field mask corresponding to `RESERVED_15_8__SHIFT`, and any subsequent SUPX/DPCS field groups.
- Register offsets, access permissions, reset values, timing requirements, and read/write/clear behavior are outside this `*_sh_mask.h` chunk.
- Runtime consumers are not visible here; sequencing for lane calibration, PLL programming, signal-detect handling, firmware configuration, and RTUNE/prescaler control must be resolved from AMDGPU display/PHY source and the matching generated address header.
