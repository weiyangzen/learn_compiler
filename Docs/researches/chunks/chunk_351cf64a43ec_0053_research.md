# Chunk Research: chunk_351cf64a43ec_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 127386-129786

## Scope

This chunk is a slice of the generated AMD DCN 4.1.0 ASIC register shift/mask header. It exports C preprocessor constants for the `DPCSSYS_CR3` DPCS/PHY indirect register namespace, mostly lane 0 TX/stat/analog fields followed by lane 1 ASIC, TX, RX, adaptation, statistic, MPHY, and analog fields.

The chunk contains 2,171 `#define` lines: 1,083 definitions ending in `__SHIFT` and 1,088 definitions ending in `_MASK`. The mismatch is from chunk boundaries: the range starts inside `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1` after several earlier shift definitions, and ends inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` before the remaining shifts and masks.

There are no functions, types, structs, enums, inline helpers, or executable statements. All visible API is register bitfield metadata.

## APIs And Exports

The public surface is macro-only. Consumers use names of the form:

- `REGISTER__FIELD__SHIFT`: the least-significant bit position of a hardware field.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for that field.

The visible macro groups include:

- Tail of lane 0 TX power control: `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, complete `TX_PSTATE_P2`, TX power-up timers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- Lane 0 RX statistic collection: load values, data masks, pattern match controls, statistic source/control selectors, sample count, statistic counters 0-6, calibration compare clock control, additional match controls, and statistic stop.
- Lane 0 digital analog TX controls: TX override outputs, termination override, termination clock override, TX equalization override outputs, analog status, TX DCC DAC override outputs, and TX override output 2.
- Lane 0 analog TX register controls: TX override measurement, power override, alternate bus, analog test buses, DCC DAC, DCC control, termination code/control, override clock, misc controls, selector mux, voltage regulator control, and reserved registers.
- Lane 1 ASIC-facing override and status blocks: lane override inputs, TX override inputs 0-5, TX override outputs, RX override inputs 0-6, RX EQ override inputs, lane ASIC input, TX ASIC input/output, RX ASIC input/output, RX CDR/VCO ASIC input, and OCLA control.
- Lane 1 TX power and TX diagnostics: TX power states P0/P0S/P1/P2, TX power-up timers, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- Lane 1 RX power, calibration, CDR, DPLL, and adaptation: RX power states P0/P0S/P1/P2, RX power-up timers, VCO calibration controls/timers/status, XAUI comma mask, RX LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptation configuration 0-9, adaptation reset, ATT/VGA/CTLE/DFE status, DFE DAC offsets, slicer controls, error slicer level, DAC selector controls, and adaptation CR bank address/data.
- Lane 1 RX statistic collection: load values, data masks, pattern match controls, statistic controls, sample count, counters 0-6, calibration compare clock control, additional match controls, and stop.
- Lane 1 MPHY and analog controls: MPHY RX PWM, termination low-speed, PWM clock stable count, TX analog override/equalization/termination controls, RX analog control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/update/termination/status fields, and the start of signal-detect override output 1.

Representative fields show the intended hardware surfaces: power-state enables, analog clock/reset/data enable sequencing, RX detect allowance, VBOOST allowance, DCC calibration, BERT pattern/error controls, RX CDR and DPLL tuning, adaptation timing and reset, CTLE/VGA/DFE status, analog override value/enable pairs, termination codes, slicer offsets, IQ phase adjustment, MPHY PWM controls, signal detect thresholds, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register order:

1. It resumes lane 0 TX power-state field definitions from a previous chunk.
2. It completes lane 0 TX power/DCC/clock/LBERT groups.
3. It enumerates lane 0 RX statistic and lane 0 TX analog control groups.
4. It switches to lane 1 at `DPCSSYS_CR3_LANE1_DIG_ASIC_LANE_OVRD_IN`.
5. It lays out lane 1 ASIC override/mirror groups, lane 1 TX power/DCC/LBERT groups, lane 1 RX power/VCO/CDR/DPLL/adaptation/statistic groups, and lane 1 MPHY/analog groups.
6. It stops after the first four shift fields of `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`.

Actual behavior is supplied by external AMDGPU/DC display register access code that combines these constants with register addresses and read/modify/write helpers. This header slice does not validate field values, branch on hardware state, or initiate register I/O.

## State

The state represented here is hardware register state, not C memory owned by the header. Major state categories visible in this range include:

- TX power sequencing state: P-state controls for reference generator, VCM hold, analog/digital clocks, word clock, reset, serial enable, data enable, RX detection allowance, VBOOST allowance, and DCC compensation calibration.
- Timing and calibration state: TX/RX power-up timers, VCO calibration controls and status, DPLL frequency and bounds, DCC DAC settings, analog calibration DAC controls, and self-clear disable bits for update clocks.
- RX recovery and adaptation state: CDR control/status, adaptation configuration timers, adaptation reset, ATT/VGA/CTLE/DFE status, DFE tap status, slicer levels, DAC selector controls, and CR-bank address/data windows.
- Statistic and diagnostic state: RX statistic match patterns, masks, source selectors, sample counters, statistic counters, stop controls, LBERT pattern controls and error state, OCLA, analog status, and MPHY stable-count fields.
- Override state: ASIC TX/RX override inputs, analog TX/RX override outputs, termination override, equalization override, VCO override, signal-detect override, MPHY override, power override, update-enable controls, and paired `*_OVRD_EN` fields.
- Analog front-end state: TX DCC, TX termination, TX equalization, ATB routing, voltage regulation, RX AFE gain/CTLE, RX scope, RX slicer, IQ phase/sense, RX termination, and signal-detect threshold/calibration fields.

Most masks in this chunk are 16-bit register masks with an `L` suffix. Full-register data windows use `0xFFFFL`; single-bit controls use one-hot masks; multi-bit fields use contiguous masks such as `0x03FFL`, `0x1FE0L`, or `0xFC00L`.

## Dependencies

This chunk depends on the broader generated-header contract:

- Include guards, licensing, and any earlier address-block context are outside this line range.
- The companion DCN 4.1.0 offset header exposes the indirect access registers `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR3_DPCSSYS_CR_DATA`, while similarly named DPCS 4.2.x offset headers contain `ixDPCSSYS_CR3_*` indirect register indices matching many names in this chunk. This suggests consumers must use the correct CR3 indirect address/data path or generated register tables outside this chunk.
- Downstream DCN 4.0.1 display code includes this header from files such as `dmub_dcn401.c`, `hw_translate_dcn401.c`, `hw_factory_dcn401.c`, `irq_service_dcn401.c`, `dcn401_clk_mgr.c`, and `dcn401_resource.c`.
- Runtime register helpers in AMD display code generally expect exact generated spelling for `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants. These constants are not useful without matching register address/index definitions and the driver-side access macros.
- Lane 0 and lane 1 definitions are structurally similar but not interchangeable: the lane prefix is part of the hardware register identity, not just documentation.

## Risks

- Boundary truncation risk: the chunk begins at line 127386, inside `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`. Earlier shifts for `TX_P1_ANA_REFGEN_EN` through `TX_P1_ALLOW_RXDET` are outside this chunk and are required for the complete register block.
- Boundary truncation risk: the chunk ends at line 129786, inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`. The later shifts and all masks for that register continue in the next chunk.
- Generated-header drift risk: manual edits to a shift or mask can silently corrupt hardware programming. This file should remain synchronized with the hardware register database and companion offset/index headers.
- Reserved-field risk: many `RESERVED_*` masks are exposed. Driver code should preserve or ignore reserved bits according to the hardware programming sequence, not treat them as ordinary feature controls.
- Override-pair risk: many controls have value and enable fields. Enabling an override with stale value bits, or setting value bits without the enable bit, can produce subtle PHY behavior differences.
- Lane-copy risk: lane 0 and lane 1 names differ only by prefix for many blocks. Using a lane 0 mask with a lane 1 index, or mixing TX and RX analog groups, can compile but address the wrong hardware field.
- Hardware side-effect risk: reset, power, clock enable, calibration trigger, DCC, RX detect, VCO, CDR, DPLL, termination, and signal-detect fields can affect live display link training or PHY stability if written out of sequence.
- Width risk: masks are emitted as `L` constants. Consumers should use unsigned or sufficiently wide integer operations when composing fields, especially where high bits such as `0x8000L` or reserved masks are involved.

## Unresolved Cross-Chunk References

- Previous chunk: required for the start of `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, including its comment and the first nine shift definitions before line 127386.
- Previous chunk: likely contains complete lane 0 TX P-state P0/P0S/P1 context needed to compare P-state layouts across all lane 0 TX power states.
- Next chunk: required to complete `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`, including `RX_ANA_SIGDET_CAL_EN`, `RX_ANA_SIGDET_CAL_EN_OVRD_EN`, `RESERVED_15_13`, and the corresponding masks.
- Next chunk: likely continues lane 1 analog RX signal-detect and TX DCC DAC override blocks, which are needed to finish the lane 1 analog register family visible at the end of this range.
- Companion generated headers: exact CR3 indirect indices and any generated register-list macros are outside this chunk. The nearby DCN offset header only shows the CR3 address/data access registers, while DPCS 4.2.x offset headers show many matching `ixDPCSSYS_CR3_*` indices.
- Runtime users: this macro-only slice does not reveal which DCN 4.1 link-training, PHY bring-up, diagnostics, or firmware-facing paths program these fields. Those call paths must be resolved from the DCN 4.0.1 display code and generated register tables.
