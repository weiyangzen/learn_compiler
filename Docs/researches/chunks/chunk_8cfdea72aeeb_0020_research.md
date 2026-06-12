# Chunk Research: chunk_8cfdea72aeeb_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`

Line range: 46201-48613

## Scope

This chunk is a slice of a generated AMDGPU DPCS ASIC register bitfield header. It contains preprocessor constants only: 2,172 `#define` entries grouped by 241 visible register comments, covering 242 distinct register-name prefixes when the partial start/end registers are included. Each register exposes `__SHIFT` constants for bit positions and `_MASK` constants for bit masks, mostly for 16-bit register fields with masks ending in `L`.

The chunk begins inside `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` and then completes the rest of lane 1 analog TX/RX mask definitions in this range. It then transitions to lane 2 digital ASIC, TX/RX power-control, RX calibration/status/adaptation/statistics, MPHY, and analog TX/RX mask definitions, ending inside `DPCSSYS_CR2_LANE2_ANA_TX_ATB2`.

## APIs and Exports

The public surface is a flat macro namespace consumed by C code that writes or reads ASIC registers. There are no functions, types, structs, enums, or inline helpers in this chunk.

Naming follows the pattern:

- `DPCSSYS_CR2_<lane/register>__<field>__SHIFT` gives the least-significant bit position for `<field>`.
- `DPCSSYS_CR2_<lane/register>__<field>_MASK` gives the bit mask for the same field.
- Register-group comments such as `//DPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0` partition the macro stream but do not affect compilation.

Major exported groups visible in this chunk:

- Lane 1 digital analog TX/RX overrides and statuses: TX equalization override pieces, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/status/termination/MPHY/sigdet/TX-DCC override fields.
- Lane 1 analog TX/RX registers: TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, clock override, misc/reserved fields, RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved fields.
- Lane 2 digital ASIC override/input/output registers: lane loopback and ACJTAG controls; TX request, pstate, rate, width, MPLLB, data-enable, beacon, cursor, async-driver, VREG bypass, pre/post-cursor, RX detection, clock master/other-lane synchronization, ASIC in/out status and ack fields.
- Lane 2 digital TX power-control registers: P0/P0S/P1/P2 power state bitfields, power-up timing fields, DCC bank address/data/DAC control/range/select/ack/address fields, TX clock alignment and LBERT control.
- Lane 2 digital RX power/calibration/control/status registers: RX P0/P0S/P1/P2 state fields, power-up timing, VCO calibration controls/timers/statuses, XAUI common mask, LBERT, CDR control/status, DPLL frequency/bounds.
- Lane 2 RX adaptation/statistics registers: adaptation configuration, reset, ATT/VGA/CTLE/DFE tap statuses, slicer and DFE offset controls, CR bank access, load/data masks, match/stat control, sample/count/status-stop fields.
- Lane 2 MPHY and analog interfaces: MPHY PWM/termination/stable-count fields; analog TX override, term-code, TX EQ, RX control/power/VCO/cal/DAC/AFE/CTLE/scope/slicer/IQ/status/termination/MPHY/sigdet/TX-DCC override; analog TX measurement/power/alt-bus/ATB fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual:

- Register comments group related shift/mask pairs.
- Lane 1 analog definitions run to `DPCSSYS_CR2_LANE1_ANA_RX_RESERVED1`.
- Lane 2 begins at `DPCSSYS_CR2_LANE2_DIG_ASIC_LANE_OVRD_IN`.
- Lane 2 then proceeds through digital ASIC override/ASIC interfaces, digital TX/RX power and calibration logic, RX adaptation/statistics, MPHY control, and digital/analog PHY control masks.

Any control behavior is implicit in downstream register programming code that combines these masks and shifts with register addresses from other headers.

## State and Data Model

The data model is hardware bitfield metadata:

- Most fields occupy a 16-bit register layout, with high reserved masks such as `0xFF00L`, `0xFFF0L`, `0xE000L`, or `0xC000L`.
- Boolean control/status bits use single-bit masks such as `0x0001L`, `0x0002L`, `0x4000L`, and `0x8000L`.
- Multi-bit fields encode rates, widths, P-states, equalization/cursor values, VCO values, calibration DAC values, counters, timers, and adaptation status values.
- Override registers commonly pair a data field with an `*_OVRD_EN`, `*_OVRD_IN_EN`, or similar enable bit. Consumers must set both the field and its override-enable bit when forcing hardware behavior.
- Status registers expose ACK, VALID, result, counter, calibration, CDR, DPLL, LBERT, adaptation, and statistical match/count fields.

The chunk does not own mutable software state. Its constants are compile-time data used to form read/modify/write values against memory-mapped or indexed hardware registers.

## Dependencies and Integration

This header chunk depends only on the C preprocessor. It has no includes or local helper dependencies in the visible range.

Integration dependencies are outside this chunk:

- Register address definitions for the same `DPCSSYS_CR2_*` registers are expected elsewhere in the ASIC register include tree.
- Downstream AMDGPU DRM display/PHY code likely uses these macros with register access helpers to shift, mask, compose, and decode register values.
- Adjacent chunks provide the missing beginning and continuation of register groups split by this chunk boundary.

Because this is generated hardware metadata, correctness depends on matching the ASIC specification for DPCS 4.2.3. The comments and macro names indicate the hardware domain, but the chunk itself does not validate values.

## Risks

- Boundary truncation: line 46201 starts after the `TX_ANA_LOAD_CLK__SHIFT` define for `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`; line 48613 ends before the mask for `DPCSSYS_CR2_LANE2_ANA_TX_ATB2__RESERVED_15_8`.
- Reserved-field masks are exported like normal masks. Driver code should avoid writing nonzero reserved bits unless the hardware specification requires preserved values in a read/modify/write path.
- Many fields have nearly identical lane 1/lane 2 names. Copy/paste mistakes between lane prefixes could silently program the wrong lane if address macros are mismatched.
- Several override-enable names are subtle and inconsistent, for example `OVRD_EN`, `OVRD_IN_EN`, `ORVD_EN`, and self-clear-disable fields. Consumers need exact macro names and semantics, not inferred spellings.
- The macros do not encode field width independently from the mask. Downstream code must mask values before shifting or use helper macros that apply the mask.
- The `L` suffix on masks assumes they are compatible with the integer width used by register helpers; consumers should avoid sign-sensitive operations or unmasked shifts.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `//DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0` comment and at least `DPCSSYS_CR2_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_ANA_LOAD_CLK__SHIFT`, which are needed to view that register group as complete.
- The following chunk contains the remaining `DPCSSYS_CR2_LANE2_ANA_TX_ATB2` mask definitions and then continues with lane 2 analog TX DCC/termination/misc and likely later RX analog groups.
- Register address definitions, include guards, and any generated-file provenance banner are outside this line range.
- Downstream call sites that use these macros are outside this chunk, so actual register programming order, locking, polling, and hardware state transitions cannot be confirmed here.
