# Chunk Research: chunk_64ca48833b85_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 65665-68077

## Scope

This chunk is a generated-style AMD DPCS 4.2.3 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no C functions, structs, enums, executable statements, storage definitions, or conditional-compilation branches in the requested range.

The range starts inside the `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` mask definitions, then covers a large part of CR3 lane 2 digital/analog PHY field definitions, and then begins the repeated CR3 lane 3 field set. The range ends inside `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`, after the `TX_ANA_DATA_RATE_MASK` definition but before the remaining masks for that register.

## APIs And Data Defined

The exposed API is a set of `#define` names used by AMDGPU/DC register access code. Each symbol encodes a register block and field name:

- `DPCSSYS_CR3_LANE2_DIG_ASIC_*`: lane 2 ASIC-facing TX/RX control, status, override, loopback, equalization, CDR/VCO, and OCLA fields. Examples include TX request/reset/rate/width, RX adaptation and CDR tracking enables, TX/RX override enables, loopback selection, and ACK/status fields.
- `DPCSSYS_CR3_LANE2_DIG_TX_PWRCTL_*`: lane 2 TX power-state programming and DCC DAC controls. This includes P0/P0S/P1/P2 state fields, power-up timers, DCC bank address/data, DAC control/range/selection/ack/address, TX clock alignment, and TX LBERT control.
- `DPCSSYS_CR3_LANE2_DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, and `DIG_RX_DPLL_*`: lane 2 RX power-state, VCO calibration, CDR, DPLL frequency, and related status fields.
- `DPCSSYS_CR3_LANE2_DIG_RX_ADPTCTL_*`: lane 2 RX adaptation configuration and status for attenuation, VGA, CTLE, DFE taps, slicer controls, adaptation reset, DAC control selectors, and CR bank access.
- `DPCSSYS_CR3_LANE2_DIG_RX_STAT_*`: lane 2 RX statistics, match-pattern, sample-count, counter, clock, and stop-control fields.
- `DPCSSYS_CR3_LANE2_DIG_MPHY_*` and `DPCSSYS_CR3_LANE2_DIG_ANA_*`: lane 2 digital-to-analog override/status fields for MPHY PWM/termination, TX analog override, TX termination and equalization, RX control/power/VCO/calibration, RX AFE/CTLE/scope/slicer, signal detect, DCC DAC, and status.
- `DPCSSYS_CR3_LANE2_ANA_*`: lane 2 direct analog TX/RX fields for override measurement, power override, alternate/test buses, DCC, termination, clocks, miscellaneous controls, CDR/deserializer, slicer, power, squelch, calibration, and analog test bus measurement/force/reserved registers.
- `DPCSSYS_CR3_LANE3_DIG_ASIC_*`: beginning of the corresponding lane 3 ASIC-facing fields, including lane override input, TX/RX overrides, TX ASIC inputs/outputs, RX ASIC output, and TX override output.
- `DPCSSYS_CR3_LANE3_DIG_TX_PWRCTL_*` and `DPCSSYS_CR3_LANE3_DIG_RX_STAT_*`: beginning of lane 3 TX power/DCC/clock/LBERT and RX statistics/match/counter/stop-control fields.
- `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT`: beginning of lane 3 analog TX override output fields, ending mid-register at `TX_ANA_DATA_RATE_MASK`.

Most fields are represented by a pair:

- `...__FIELD__SHIFT`: the bit offset for the field.
- `...__FIELD_MASK`: the bit mask for the field, generally a 16-bit `L`-suffixed hexadecimal literal in this DPCS slice.

Several fields also encode reserved bits, such as `RESERVED_15_2`, `RESERVED_15_11`, or plain `RESERVED`, which document the unused portions of the hardware register word and preserve full bit layouts for generated consumers.

## Control Flow

There is no runtime control flow in this chunk. The only parse-time behavior is preprocessor symbol definition.

The implied external control flow is register composition and decoding: driver code includes this header, combines these `_SHIFT` and `_MASK` constants with companion register address constants, and then reads or writes DPCS MMIO/indirect registers. Consumers are expected to shift values into place, mask values out of register reads, or use AMD register helper macros that take field names and generated masks.

## State And Data Effects

This chunk has no direct state mutation. It describes mutable hardware state in CR3 lane 2 and part of CR3 lane 3:

- Link/PHY lane state: lane TX-to-RX serial loopback, RX-to-TX parallel loopback, lane master/shift synchronization, clock ready, reset, invert, request, low-power detect, pstate, rate, width, MPLL selection, disable, detect-RX request, ACK, and RX detect result.
- TX electrical state: main/pre/post cursor values, beacon/asynchronous TX controls, analog clock/data/refgen/VCM/word-clock/MPLL/reset/serial/data-rate controls, driver source, termination code, equalization, DCC DAC, and TX power-up state timing.
- RX electrical state: termination, PWM, VCO/CDR/DPLL, CDR SSC/alignment/clock-shift, AFE attenuation/VGA, CTLE boost, DFE taps, slicer offsets/levels, squelch, calibration, analog phase/IQ controls, and adaptation status/reset.
- Test/debug state: LBERT controls/errors, OCLA flags, RX statistics match masks/patterns/counters, sample counters, correlation/stat source selection, stop bits, and analog test-bus/measurement controls.
- Override state: many registers expose a value bit adjacent to an `_OVRD_EN` bit, indicating a common hardware pattern where software can force analog or digital control signals instead of allowing normal PHY logic to drive them.

Correctness of these constants affects all downstream register operations that use the generated names. The constants themselves allocate no storage.

## Dependencies

Visible dependencies are naming and generated-header conventions rather than C include dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` is the expected companion header that provides register address or offset constants for the same DPCS 4.2.3 block. This chunk provides only field shifts and masks.
- AMDGPU/DC register helper macros and accessors outside this file are responsible for applying these masks and shifts to actual register reads/writes.
- The field layouts depend on the AMD DPCS CR3 lane hardware specification. Names such as `PSTATE`, `MPLLB_SEL`, `CDR`, `DPLL`, `VCO`, `DFE`, `CTLE`, `LBERT`, and `OCLA` imply DisplayPort/PHY lane control semantics that are not implemented in this header.
- The lane 2 and lane 3 sections are part of a larger repeated-lane register schema. Earlier and later chunks are needed to confirm complete symmetry across all lanes and to map each field definition to its address constant.

No local includes, macros with parameters, or compile-time conditionals are visible in this line range.

## Risks And Invariants

- Chunk boundaries split register blocks. The first visible lines are only the mask half of `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN`, and the final visible lines are only the beginning of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` masks.
- Shift/mask pairs must remain consistent. Single-bit shifts should map to one-bit masks, multi-bit fields such as pstate/rate/width/cursor/tap values must keep the mask width implied by the hardware, and reserved masks should fill only unused bits.
- The lane 2 and lane 3 definitions are highly repetitive. A wrong lane number, register suffix, typo in an override-enable field, or copied mask from a nearby lane could compile cleanly while programming the wrong hardware bit.
- Several generated names contain spelling irregularities that are part of the exported macro API, such as `SHIFT_MASTER_LANE_ORVD_EN`. Consumers may rely on the exact spelling, so cleanup-style renames would be breaking.
- Reserved fields are still part of the generated layout. External code should not write arbitrary values into reserved bits unless hardware documentation explicitly permits it.
- The literals use `L` suffixes and are generally 16-bit masks. Consumers should treat them as unsigned register bit patterns to avoid signedness surprises when promoted in expressions, even though this chunk does not contain high 32-bit masks.
- These constants encode hardware sequencing-sensitive controls, but sequencing, locking, polling, and delay requirements are not visible here. Register writes using reset, power, calibration, DPLL, or CDR fields need guidance from surrounding driver code or hardware docs.

## Unresolved Cross-Chunk References

- The complete `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` block starts before line 65665; this chunk sees only its masks, not its comment or shift definitions.
- The rest of `DPCSSYS_CR3_LANE3_DIG_ANA_TX_OVRD_OUT` continues after line 68077, including at least the remaining reserved, div4, RX detect, and override-enable masks.
- Lane 2 definitions before this chunk are needed to understand the preceding lane 2 override/status blocks and to verify the start of this chunk against the full lane 2 sequence.
- Lane 3 definitions after this chunk are needed to complete the lane 3 analog TX block and to see the rest of lane 3 RX/TX analog and adaptation coverage.
- Other lane sections in the same file are needed to determine whether CR3 lane 2 and lane 3 are exact replicas of lane 0/1 schemas or have hardware-specific omissions.
- Runtime users, register address constants, and access ordering are outside this `_sh_mask` chunk and must be researched in companion offset headers and AMDGPU/DC source files.
