# Chunk Research: chunk_31bf1e8c2341_0042

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 97759-100179

## Scope

This chunk is a generated AMD DPCS 4.2.2 ASIC register shift/mask header slice. It contains C preprocessor constants only: register field `__SHIFT` values and matching `_MASK` values for 16-bit hardware registers. There are no C functions, structs, inline helpers, branches, loops, or data objects in this line range.

The range starts in the middle of `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2` and then covers the tail of RAWAON lane 2, the full visible RAWAON lane 3 group, a generic `RAWAONLANEX` group, shared SUPX digital and analog controls, MPLLA/MPLLB configuration and status fields, clock/reset timing fields, and the first RTUNE timing counter register.

## APIs And Constants

The public API surface is the macro namespace exported to other AMDGPU display code:

- `DPCSSYS_CR4_*__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR4_*__<FIELD>_MASK` gives the field mask for extracting or composing register values.
- `DPCSSYS_CR4_RAWAONLANE2_*`, `DPCSSYS_CR4_RAWAONLANE3_*`, and `DPCSSYS_CR4_RAWAONLANEX_*` encode per-lane analog-on control/status fields.
- `DPCSSYS_CR4_SUPX_DIG_*` and `DPCSSYS_CR4_SUPX_ANA_*` encode shared supervisor, PLL, bandgap, clock/reset, and RTUNE controls.

The lane-oriented constants cover these register families:

- The opening partial `RAWAONLANE2_DIG_RX_OVRD_OUT_2` fields expose RX PMA termination override enables/values, VREFGEN enable override masks, SQ output override masks, and reserved bits.
- The remaining `RAWAONLANE2` tail covers RX signal-detect override/calibration fields, signal-detect HF/LF code registers, VREFGEN enable, IOFF/ICONST/VREFGEN calibration code registers, RX DCC calibration code banks for I/Q common/data paths, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware MM/adaptation/calibration config, lane transceiver mode override/input, RX signal-detect filter config, and TX DCC config.
- The `RAWAONLANE3` group mirrors the per-lane calibration and adaptation controls for lane 3: AFE/CTLE IDAC offsets, RX IQ/FOM/adaptation outputs, DFE summer/phase/data/bypass/error offsets, even/odd reference levels, phase-adjust tables, MPLLA/MPLLB coarse tune, init power-up done, ATT/VGA/CTLE/DFE tap adaptation values, fast startup/adaptation/calibration flags, slicer controls, common-calibration status, adaptation control words, MPLL disable bits, TX/RX override inputs, LOS mask and signal-detect filter controls, stats, RX override outputs, RX signal-detect calibration/code, VREFGEN, DCC calibration, TX DCC, firmware config, lane mode, and signal-detect config.
- The `RAWAONLANEX` group repeats the same generic lane-X form of the lane 3 register set, likely for table-driven or instance-agnostic consumers that select a lane by offset elsewhere.

The SUPX digital constants cover:

- ID code low/high full-word fields.
- Reference clock override input fields for reference clock enable/source/range, bandgap enable, HDMI mode, and pre-high-power override.
- Symmetric MPLLA/MPLLB div-clock and HDMI-clock override inputs.
- Symmetric MPLLA/MPLLB override input groups for enable, dividers, VCO/fractional-N/SSC/PMIX/word-div2 controls, multiplier, fractional quotient/remainder/denominator, charge-pump proportional/integral controls, and gearshift charge-pump overrides.
- Supervisor override fields for prescaler override, RTUNE request/override, TX calibration code, alternate low-power reference clock selection, supervisor output/status, level overrides, debug, ASIC input, level ASIC input, and bandgap ASIC input.

The SUPX analog constants cover:

- Prescaler analog test bus, measurement, fast-start, boost, and hysteresis control.
- RTUNE analog test bus and DAC/chop/mode/reference controls.
- Bandgap and reference selection registers for VBG/VPHUD/VPLL/RTUNE references, bypass/chop/temp-measurement/ATB selection, TX swing reference, power measurement switching, and RX VCO/calibration reference selection.
- Symmetric analog MPLLA/MPLLB groups for miscellaneous overrides, analog override of enable/calibration/feedback clock/reset, ATB measurement selections, PLL charge-pump/VREF/filter/control tuning, standby/lock/SPO controls, and reserved/DLL/divider bypass fields that still have named masks.

The later MPLL power-control constants cover symmetric MPLLA/MPLLB runtime control/status:

- `*_MPLL_PWR_CTL_MPLL_OVRD` fields for override select, FBDIG clock, PCLK, fast power-up/lock, DTB selection, and div10 enable.
- `*_MPLL_PWR_CTL_STAT` fields for FSM state, right/left lane ownership, PCLK/output/FBCLK enable, calibration, reset, analog enable, and lock status.
- DAC max-range and DAC input, lock/stable timers, gearshift/preset timers, PCLK enable/disable/powerdown timers, calibration override, analog DAC output, and SSC spread-type override.

The trailing clock/reset and RTUNE constants cover:

- Bandgap supervisor/lane/kick-start power-up timing and state-update enable.
- Reference regulator fast-start timing and VPHUD reference enable/select inputs.
- RTUNE debug controls, RX/TX calibration enable, fast RTUNE, analog termination control, aggregate status/DTB fields, RX/TX up/down set values, RX/TX up/down status, and `RTUNE_CONFIG_CNT0` timing nibbles for result, evaluation, reset, and acknowledge phases.

## Control Flow

There is no runtime control flow in this chunk. Hardware behavior is represented declaratively through field locations:

- External MMIO helper code will compose values by shifting field values by `__SHIFT`, masking them with `_MASK`, and writing the paired register address from an offset header.
- Override-enable fields such as `*_OVRD_EN`, `*_OVR_EN`, `*_OVRD_SEL`, `*_OVRD_ENABLE`, `*_CLK_SYNC_OVRD_EN`, `*_MPLL_CAL_OVRD_EN`, and `*_CP_*_OVR_EN` imply hardware muxing between automatic sequencer values and software-provided values.
- Status fields such as `*_DONE`, `*_STAT`, `*_LOCK`, `*_FSM_STATE`, `*_PWRUP_DONE`, `*_INIT`, and signal-detect inputs are intended for external polling or diagnostics.
- Timing fields define hardware sequencer intervals but do not implement sequencing in this header.

## State

The chunk names several categories of hardware state:

- RX analog/adaptation state: AFE and CTLE offsets, VGA/ATT/CTLE/DFE tap adaptation results, DFE data/phase/error/bypass offsets, slicer controls, IQ phase adjustment, FOM, adaptation done, and generic adaptation control words.
- RX signal-detect state: LF/HF signal-detect enable and output overrides, thresholds, calibration enable, HF/LF calibration tune codes, filter counters, LF hold, LOS masks, and filtered/unfiltered signal-detect status.
- DCC/calibration state: RX DCC ICM/IDF/QCM/QDF calibration codes for banks 0 and 1, TX DCC bank address/data/control/config, IOFF/ICONST/VREFGEN calibration code registers, and VREFGEN enable.
- Lane power and mode state: init power-up done, phase-2 power-up done, fast startup/adaptation/calibration shortcuts, common-calibration MPLL/RCAL init/done status, per-lane MPLLA/MPLLB disable, TX/RX override inputs, and lane transceiver mode override/input.
- Shared clock/reference state: reference clock source/range/enable, bandgap enable, HDMI mode, prescaler override and analog controls, VPHUD/reference regulator controls, and bandgap/reference analog selections.
- MPLL A/B state: enable, standby, output/div/HDMI clocks, VCO frequency, multiplier, fractional-N quotient/remainder/denominator, SSC peak/stepsize/spread type, PMIX, charge-pump and gearshift charge-pump settings, clock sync override, calibration force/override, lock state, FSM state, lane ownership, analog enable/reset/feedback clock state, DAC range/output, and power-control timers.
- RTUNE state: manual/debug tune fields, RX/TX calibration enables, fast tune, analog termination control, status, set values, TX up/down and RX status, and counter timing for RTUNE result/eval/reset/ack phases.
- Reserved and `NC` fields are explicitly represented as masks. They are part of the register layout even when software should normally preserve them.

## Dependencies

This header range depends only on the C preprocessor. Practical use depends on code and generated headers outside this chunk:

- Register address/offset macros must come from the paired DPCS 4.2.2 offset header or adjacent ASIC register headers; this file only provides bit positions.
- AMDGPU/DC display MMIO accessors elsewhere must combine these macros with register addresses and instance/lane selection.
- Hardware semantics, valid enumerations, reset values, and timing units are not present in this chunk and must come from the DPCS 4.2.2 register specification or driver tables.
- The `RAWAONLANEX` generic lane macros require external instance mapping. This chunk does not say how `LANEX` relates to physical lanes, lane 2, or lane 3.
- The MPLLA/MPLLB and SUPX analog sections rely on external sequencing code to decide when overrides, calibration requests, lock polling, and clock/reset timers can be safely changed.

## Risks

- This is generated low-level register ABI. Renaming, deleting, or hand-adjusting a macro can break consumers across the AMD display stack even though there is no compile-time type relationship.
- Many controls are value plus override-enable pairs. Writing only the value may do nothing; writing the override-enable bit at the wrong time may bypass hardware firmware sequencing.
- PLL, reference-clock, bandgap, VPHUD, RTUNE, DCC, AFE, CTLE, DFE, and signal-detect fields are signal-integrity critical. Incorrect values can cause link training failures, unstable clock lock, incorrect detection, or display bring-up regressions.
- Reserved and `NC` bits occupy explicit masks. Full-register writes must preserve unknown or reserved bits unless the caller is using a known-good hardware initialization value.
- MPLLA and MPLLB are largely symmetric but separate. Copying an A-side macro into a B-side path, or mixing analog and digital A/B controls, can silently program the wrong PLL path.
- `RAWAONLANE3` and `RAWAONLANEX` are also largely mirrored. Consumers must use the correct concrete-lane or generic-lane namespace with the matching address offsets.
- Multi-register values are split across numbered registers, such as SSC peak/stepsize, fractional-N quotient/remainder/denominator, RTUNE counter groups, and DCC bank address/data. Partial updates can leave hardware in an inconsistent state.
- Fast flags and manual debug/tune fields can shortcut normal calibration paths. They are useful for bring-up or debug but risky in production sequencing without matching hardware requirements.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR4_RAWAONLANE2_DIG_RX_OVRD_OUT_2` begins before line 97759. This chunk includes the later shifts and all masks visible from line 97763 onward, but the register header and earlier shift definitions for VREFGEN, SQ output, and term ACDC value start outside this range.
- The lane 2 group itself began in earlier chunks. This range contains only its tail after RX override output 2.
- `DPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG_CNT1` and `DPCSSYS_CR4_SUPX_DIG_RTUNE_TX_CAL_CODE` begin immediately after line 100179, so this chunk only captures `RTUNE_CONFIG_CNT0` from the RTUNE timing/config sequence.
- Register address macros, reset defaults, legal values, and enum meanings are outside this chunk.
- Driver usage sites, polling loops, link-training sequences, and table-driven initialization flows that consume these masks are outside this chunk and cannot be verified here.
