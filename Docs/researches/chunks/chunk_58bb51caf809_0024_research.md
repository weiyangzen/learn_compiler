# Chunk Research: chunk_58bb51caf809_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 55938-58401

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in DPCSSYS CR2 RAWAON lane, supervisor, analog PLL, rtune, and generic LANEX ASIC override/status registers.

The range is data-only header content. It defines no functions, structs, enums, storage, or executable logic. The visible API consists of `#define` constants with names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants are meant to pair with register offsets from `dpcs_4_2_3_offset.h`; the chunk itself does not define addresses.

The requested slice begins inside the prior `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` block and ends inside `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0`, before that register's mask constants and the following `LANEX_DIG_ASIC_LANE_ASIC_IN` block.

## APIs And Data Defined

- The public macro API contains 2,140 `#define` lines in this range: 1,179 `__SHIFT` macros and 961 `_MASK` macros.
- The field macros describe 16-bit register layouts. Most masks have `L` suffixes and values from `0x0001L` through `0xFFFFL`; this DPCS 4.2.3 header uses compact 16-bit masks in this chunk.
- The visible macro families are:
  - `DPCSSYS_CR2_RAWAONLANE2_*`: trailing lane-2 lane-transceiver mode override, lane-transceiver mode input, RX signal-detect config, and TX DCC config fields.
  - `DPCSSYS_CR2_RAWAONLANE3_*`: complete lane-3 RAWAON digital field definitions for RX adaptation, DFE offsets, MPLL coarse tune, startup/power status, fast flags, signal detect, calibration, DCC, firmware config, and lane mode control.
  - `DPCSSYS_CR2_RAWAONLANEX_*`: the generic RAWAON lane-X version of the same field layout seen for lane 3, with identical register themes and mostly identical bit positions.
  - `DPCSSYS_CR2_SUPX_DIG_*`: supervisor digital control/status fields for ID code, reference clock overrides, MPLLA/MPLLB clock overrides, MPLL override and ASIC input mirrors, supervisor override output, level and bandgap controls, PLL power-control state, clock/reset timers, rtune control/status, analog override outputs, and analog status.
  - `DPCSSYS_CR2_SUPX_ANA_*`: analog supervisor fields for prescaler, rtune, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved registers.
  - `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: beginning of generic lane-X ASIC-side override fields for lane loopback, TX override inputs/outputs, RX override inputs, RX equalization override inputs, and the first RX override output register.
- Count by visible prefix: 17 lane-2 RAWAON defines, 416 lane-3 RAWAON defines, 416 generic RAWAONLANEX defines, 855 SUPX digital defines, 214 SUPX analog defines, and 222 LANEX digital ASIC defines.

Notable field groups include:

- RX adaptation and DFE state: `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP1` through `TAP5`, `RX_ADAPT_DONE`, DFE even/odd reference levels, data/error/bypass VDAC offsets, IQ phase adjust, and adaptation control registers.
- Fast path and calibration switches: `FAST_FLAGS` and `FAST_FLAGS_2` bits for startup, RX adaptation, AFE/DFE/bypass/reflvl/IQ calibration, TX/RX DCC calibration, VPHUD/VREF calibration, RX signal-detect calibration, VCO wait/calibration, and TX common-mode/RX-detect shortcuts.
- Signal detect and LOS: `RX_SIGDET_CONFIG`, `RX_SIGDET_FILT_CTRL`, `RX_SIGDET_CAL`, HF/LF code registers, `SIGDET_OUT_OVRD`, and `SIGDET_OUT_IN`.
- PLL and clock controls: MPLLA/MPLLB coarse tune, supervisor refclk selection, divided/HDMI clock overrides, MPLL override inputs, SSC peak/step size, charge-pump overrides, MPLL power-control status/timers/calibration, and spread-type fields.
- Analog and tuning controls: bandgap, prescaler, rtune target/stat values, TX calibration code, PLL control bits, PLL reserved fields, and analog override output mirrors.
- ASIC lane interface overrides: TX/RX request/data-enable/pstate/rate/width/PLL-selection/de-emphasis/pre/post-cursor/electrical-idle/reset/invert/termination/equalization fields, plus corresponding override-enable bits.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is compile-time and macro-substitution based:

1. A display resource file, including `dcn316_resource.c`, includes `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
2. DPCS register tables and helper macros paste register and field tokens into the generated offset, shift, and mask macro names.
3. Runtime code uses the resulting constants when reading, writing, or updating MMIO fields for DisplayPort/PHY/DPCS bring-up, clocking, training, calibration, and lane control.

Wrong values in this chunk would not change C control flow directly, but they would make later register-field updates operate on the wrong bits. That can change hardware behavior during link setup, calibration, PLL programming, reset sequencing, signal detection, or TX/RX override handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants describe mutable hardware state accessed elsewhere through MMIO.
- RAWAON lane fields expose per-lane receiver adaptation state, DFE calibration values, signal-detect results/configuration, lane mode, DCC calibration, firmware adaptation knobs, and power-up status.
- SUPX digital and analog fields expose shared/supervisor state for reference clocks, PLLs, bandgap, rtune, analog test/override paths, MPLL power-control state machines, timer thresholds, and calibration status.
- LANEX ASIC fields expose generic lane control and observation state at the PHY/ASIC boundary, including overrideable TX/RX requests, pstate/rate/width, polarity inversion, low-power detect, reset, termination, equalization, loopback, and acknowledgement/status bits.
- Many fields come in value plus `*_OVRD_EN` pairs. Consumers must set both consistently when forcing hardware inputs; setting only a value bit without the enable bit generally leaves the hardware-controlled path active.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` together with `dpcs_4_2_3_offset.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; it supplies `ixDPCSSYS_*` register addresses that pair with these field masks and shifts.
- Consumers are expected to use AMD display register access/update helpers and token-pasting register-table macros from the DC/DIO/DPCS code. This chunk only supplies field metadata.
- Neighbor generated DPCS headers, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and DCN-integrated variants, define similar field names. Similarity is useful for comparison but not authoritative for this ASIC.
- The source database or generator for these ASIC register definitions is not present in the chunk; numeric fields should be treated as generated hardware contracts.

## Risks And Invariants

- The central invariant is exact field layout fidelity. A wrong shift or mask can silently write a neighboring control bit in hardware while still compiling cleanly.
- Shift and mask macros for the same field must remain paired. For example, multibit fields such as `REF_CLK_RANGE`, `PSTATE`, `RATE`, `WIDTH`, `TX_VBOOST_LVL`, `TX_EQ_MAIN`, `EQ_DFE_TAP1`, and `EQ_DFE_TAP2` rely on the mask width matching the shift.
- Reserved masks are part of the documented layout and should not be reused casually. Some reserved fields occupy high bits such as `RESERVED_15_13`, `RESERVED_15_10`, or `RESERVED_15_9`.
- RAWAONLANE3 and RAWAONLANEX blocks are highly repetitive. Mechanical edits can easily update one instance but not the generic lane-X variant, or vice versa.
- MPLLA and MPLLB supervisor blocks are paired with nearly identical shapes. Copy/paste errors between A and B PLL fields would compile but direct writes to the wrong PLL control path.
- Override fields often have paired value and enable bits. Software sequencing must preserve expected ordering around reset, power, PLL, and signal-detect controls.
- The chunk includes both input override registers and output/status mirrors. Treating status fields as writable controls, or treating override inputs as passive status, would be a caller-side bug.
- Local validation must account for chunk boundaries: the first visible lines are not the start of a register block, and the last visible register block is incomplete.

## Unresolved Cross-Chunk References

- Lines before 55938 contain the beginning of `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` and earlier lane-2 RAWAON field definitions. This chunk only sees that block's final reserved shift and masks.
- Lines after 58401 contain the remaining `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` shifts/masks and subsequent generic LANEX ASIC input/status blocks.
- Address definitions for every register named here are outside this chunk in `dpcs_4_2_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Runtime users of these exact field macros are outside the requested range. The chunk shows the hardware field API, but not the driver sequences that decide when to program or poll each field.
- The generated source of truth for field widths, reserved bits, and ASIC-version differences is not visible, so cross-version differences must be verified against the corresponding offset/sh-mask headers or hardware database rather than inferred from names alone.
