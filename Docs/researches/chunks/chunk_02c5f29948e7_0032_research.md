# Chunk Research: chunk_02c5f29948e7_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 75431-77854

## Scope And Role

This chunk is a generated AMDGPU DPCS 4.2.3 register field mask header section. It defines C preprocessor constants for bit shifts and masks; it does not define functions, structs, enums, or executable logic.

The visible API is the macro namespace for CR3 DPCS supervisor/common/lane registers. Downstream AMD display/link code uses these macros with companion register address headers and register read/modify/write helpers to compose or decode 16-bit hardware register words.

The range starts in the middle of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL`, covers the remaining CR3 raw always-on lane X calibration fields, a large CR3 `SUPX` common/supervisor/PLL/analog block, and most of a CR3 `LANEX` TX/RX control block through the first line of `RX_ADPTCTL_ADPT_CFG_9`.

## APIs And Visible Entry Points

The exported names follow the generated convention:

- `DPCSSYS_CR3_*__FIELD__SHIFT`: bit position for a field in the register word.
- `DPCSSYS_CR3_*__FIELD_MASK`: bit mask for isolating or clearing that field.
- Register comment markers such as `//DPCSSYS_CR3_SUPX_DIG_REFCLK_OVRD_IN` group the macros that immediately follow.

Major visible register families:

- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: RX signal-detect calibration/tune fields, RX VREF generator enable, calibration code fields, RX DCC calibration codes for I/Q common/data-fine paths, TX DCC bank address/data/control, MPLL bandgap control, signal-detect override/input mirrors, firmware config words, lane transceiver mode override/input, RX signal-detect filter config, and TX DCC config.
- `DPCSSYS_CR3_SUPX_DIG_*`: ID code words; reference-clock, MPLLA/MPLLB divide/HDMI/SSC/fractional/charge-pump override inputs; supervisor override input/output; prescaler and level controls; debug; ASIC input mirrors; bandgap and charge-pump mirrors; MPLL power-control override/status/timer/calibration/DAC fields; clock/reset power-up timing; RTUNE config/status/set/stat fields; and digital-to-analog override/status outputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: analog prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous/override/ATB/control/reserved fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: lane, TX, RX, equalizer, CDR/VCO, OCLA, ASIC input, override input, and override output fields. These cover request/ack, pstate, rate, width, data enable, MPLL select, TX cursor values, HDMI mode, polarity, low-power detect, RX CDR/alignment, EQ parameters, VCO/ref load, and status mirrors.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX P-state definitions for P0, P0S, P1, and P2; TX power-up timing fields; TX DCC bank/DAC controls; TX clock alignment; and TX LBERT controls.
- `DPCSSYS_CR3_LANEX_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_LBERT_*`, `RX_CDR_*`, `RX_DPLL_*`, and `RX_ADPTCTL_*`: RX P-state definitions, RX power-up timing, VCO calibration controls/status, RX alignment mask, RX LBERT control/error fields, CDR gain/counter/status fields, DPLL frequency/bounds, and adaptation controller config fields `ADPT_CFG_0` through the first shift of `ADPT_CFG_9`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative register metadata.

The local structural flow is sequential:

1. Finish the tail of `RAWAONLANEX` signal-detect calibration and define additional raw always-on lane calibration, DCC, firmware, and signal-detect fields.
2. Define CR3 `SUPX` digital common controls for reference clock selection, MPLLA/MPLLB configuration, supervisor handshakes, prescaler/level state, ASIC input mirrors, MPLL power-control state machines, RTUNE, and analog override outputs.
3. Define CR3 `SUPX` analog control fields for prescaler, RTUNE, bandgap, MPLLA, and MPLLB.
4. Define generic CR3 `LANEX` lane/TX/RX override and ASIC mirror fields.
5. Define lane TX power-control P-states/timers/DCC/test controls.
6. Define lane RX power-control P-states/timers, VCO calibration, LBERT/CDR/DPLL, and adaptation controller configuration fields, ending mid-register at `ADPT_CFG_9`.

Downstream control flow is expected to come from register programming sequences that include this header, mask out old field values, shift new values by `__SHIFT`, and apply `_MASK` constants during register writes or status polling.

## State And Data

All state represented here is hardware state encoded in register bitfields. Most masks are 16-bit constants with an `L` suffix, indicating the generated convention treats each register as a 16-bit field container even though the literal type may be wider in C.

Important state categories:

- Calibration and signal-detect state: LF/HF signal-detect thresholds, calibration enable bits, LF/HF tune codes, signal-detect output overrides, RX signal-detect filter counters/hold, RX VREF pull-up, firmware calibration/adaptation config, and raw DCC calibration result/code fields.
- Clock and PLL state: reference clock enable/source/range, bandgap enable, HDMI mode, MPLLA/MPLLB divide clock multipliers, HDMI dividers, VCO/frequency/SSC/fractional settings, charge-pump proportional/integral settings, PLL lock/status state, MPLL timers, DAC range/calibration data, spread-spectrum generator spread type, and PCLK-stable timers.
- Supervisor and analog state: supervisor request/ack paths for RTUNE and prescaler, TX calibration code overrides, prescaler DCO and clock-detect fields, level detect/ASIC mirrors, analog bandgap controls, MPLL analog controls, ATB selections, reserved analog words, RTUNE config counters, RTUNE RX/TX set values and status values, and analog override outputs.
- Lane override and mirror state: lane loopback enables, TX/RX request and data enable, P-state/rate/width, MPLL select, TX cursor/pre/post controls, HDMI mode, polarity, low-power detect, DC coupling, FIFO and MPHY mode, reset, TX/RX ACK and detection status, RX equalization, RX VCO/ref load values, CDR tracking/SSC/alignment, CDR clock shift, lock mode, and phase shift.
- TX power/test state: TX P0/P0S/P1/P2 analog and digital enables, reset/serial/data enables, RX detect allowance, VBOOST allowance in P2, DCC compensation calibration, TX power-up timing splits across several registers, DCC DAC selection/request/update/ack, clock alignment shifts and FIFO bypass, and TX LBERT pattern/error trigger controls.
- RX power/calibration/test state: RX P0/P0S/P1/P2 analog AFE/clock/deserializer/CDR enables, VCO reset/continuous calibration, digital clock enable, RX power-up timing, VCO calibration mode/targets/timers/status, XAUI comma alignment mask, RX LBERT sync/error count, CDR phase detector/gain/SSC counters/status, DPLL frequency and bounds, and adaptation controller enables, thresholds, gains, saturation, and initial error values.

## Dependencies

This chunk depends on the generated AMDGPU ASIC register include ecosystem:

- Companion DPCS 4.2.3 offset/address headers provide register addresses. This file only provides field positions and masks.
- Earlier and later sections of `dpcs_4_2_3_sh_mask.h` provide adjacent register definitions in the same macro namespace.
- Callers depend on the exact generated spelling, including register prefixes, field names, case, and `_OVRD_EN`/`_OVR_EN` variants.
- Register access helper macros/functions elsewhere in the AMDGPU driver are expected to combine address macros with these masks/shifts for read/modify/write operations.

The generated pattern is itself a dependency: each complete register group usually has all shift definitions followed by matching mask definitions. Several data-only fields expose only a `DATA__SHIFT` or full-width `DATA_MASK` where the generator has no separate subfields.

## Risks And Edge Cases

- The chunk starts mid-register at `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL__RESERVED_15_7__SHIFT`. The earlier comment marker and the first shift definitions for LF/HF threshold and calibration enable are outside this range.
- The chunk ends after only `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9__ERR_SLE_ADPT_INIT__SHIFT`. Its remaining shift/mask definitions are outside this range, so this chunk alone cannot fully describe `ADPT_CFG_9`.
- Some `DATA__SHIFT` fields have no visible matching `DATA_MASK` in this chunk, for example `FW_MM_CONFIG`, `TX_DCC_CONFIG`, and ID code words. This may be intentional generator output, but consumers need the companion address/register-width convention to know whether the field is full-width.
- Many fields use value/enable pairs such as `*_OVRD_VAL` with `*_OVRD_EN`, or state bits with corresponding override-enable bits. Setting only the value bit may not affect hardware; setting an enable bit with stale value bits may force an unintended state.
- Reserved fields are explicitly given masks. Downstream read/modify/write paths should avoid writing arbitrary reserved bits unless the hardware programming sequence requires preserving the read value.
- MPLLA and MPLLB blocks are near mirrors. Copying an `MPLLA` mask into an `MPLLB` register, or vice versa, can compile cleanly while programming the wrong register field.
- TX/RX P-state groups are repeated across P0, P0S, P1, and P2 with similar layouts but not identical fields. P2 adds `ALLOW_VBOOST` and shifts the DCC compensation bit relative to P0/P0S/P1.
- Several multi-word values are split across registers, such as SSC peak/stepsize, fractional quotient/remainder/denominator, TX VCM/VBOOST timing, and VCO/ref load/status values. Callers must update all pieces consistently.
- Masks are literal hardware contracts. Manual edits can silently corrupt link training, PLL lock, calibration, power sequencing, or signal-detect behavior while still compiling.

## Unresolved Cross-Chunk References

- The full beginning of `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_SIGDET_CAL` is immediately before line 75431 and is required for a complete field list.
- The remainder of `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`, including `ERR_SLO_ADPT_INIT` and masks, starts after line 77854.
- Later chunks are needed for RX adaptation reset/status fields after `ADPT_CFG_9`, including attenuation, VGA, CTLE, and DFE tap status/control groups.
- Earlier chunks are needed for preceding raw always-on lane X override registers, especially the `RX_OVRD_OUT_*` signal-detect and PMA override fields that feed into the calibration/status macros at this chunk boundary.
- Register address definitions and any higher-level AMDGPU programming sequences are not present in this shift/mask header; they must be resolved from companion generated DPCS headers and driver source.
