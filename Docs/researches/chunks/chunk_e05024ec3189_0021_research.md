# Chunk Research: chunk_e05024ec3189_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 47705-50067

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It contains C preprocessor constants for bitfield shifts and masks under the `DPCSSYS_CR2` register namespace. The range is not a complete semantic unit: it starts in the tail of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2` and ends in the middle of `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`.

The content is data-only register metadata. There are no functions, structs, enums, inline helpers, runtime branches, or direct MMIO operations in this chunk. The visible fields describe lane 1 receive/adaptation/analog/TX/RX blocks and then the start of lane 2 ASIC override, TX power/control, RX power/VCO/CDR/adaptation blocks.

This slice contains 2,139 `#define` lines and 224 register comment headers. The visible macros are mostly paired field definitions of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU display/link code and generated register access tables:

- `DPCSSYS_CR2_LANE1_*__SHIFT` and `DPCSSYS_CR2_LANE1_*_MASK` constants for the end of lane 1 RX VCO status, lane 1 digital RX alignment/LBERT/CDR/DPLL/adaptation/status controls, lane 1 digital analog override/status controls, and lane 1 analog TX/RX controls.
- `DPCSSYS_CR2_LANE2_*__SHIFT` and `DPCSSYS_CR2_LANE2_*_MASK` constants for lane 2 ASIC input/output/override registers, TX power-state and DCC controls, TX clock/LBERT controls, RX power-state/VCO calibration, and the beginning of RX CDR/DPLL/adaptation controls.
- Each `__SHIFT` macro gives the bit offset for a field. Each `_MASK` macro gives the already-positioned bit mask, generally within 16-bit register payloads such as `0x0000FFFFL`.
- Reserved fields are included as first-class macros, for example `RESERVED_15_10`, `RESERVED_15_11`, and `RESERVED_15_15`. Consumers normally avoid writing meaningful values into these fields, but their masks help generated tooling describe full register layouts.

Major visible register families include:

- Lane 1 digital RX: XAUI comma alignment mask, LBERT mode/error, CDR control/status, DPLL frequency and bounds, adaptation configuration 0-9, reset, ATT/VGA/CTLE/DFE status, slicer levels, DAC select, CR bank access, and statistic/match/counter controls.
- Lane 1 MPHY and digital analog override: RX PWM/termination/stability controls, TX override outputs, TX termination/equalization overrides, RX control/power/VCO overrides, calibration, DAC, AFE, scope, slicer, phase/IQ calibration, analog status, MPHY and signal-detect overrides, and TX DCC override fields.
- Lane 1 analog TX/RX: TX measurement/power/alternate-bus/ATB/DCC/termination/clock/misc/reserved fields and RX clock/CDR/slicer/power/squelch/calibration/ATB/reserved fields.
- Lane 2 digital ASIC interface: lane, TX, RX, RX EQ, RX CDR/VCO ASIC input/output fields plus matching override input/output fields.
- Lane 2 TX/RX control: TX P-state fields, TX power-up timers, TX DCC DAC controls/ack/address, TX clock align and LBERT controls, RX P-state fields, RX power-up timers, RX VCO calibration controls/status, RX alignment/LBERT/CDR/DPLL controls, and RX adaptation config 0-8.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through compile-time register-access expressions in other code:

1. A source file includes this shift/mask header together with the matching DPCS 4.2.0 offset header.
2. Register helper macros paste the symbolic register and field names into `*_MASK` and `*__SHIFT` tokens.
3. Callers use the masks and shifts to compose values for MMIO writes, extract fields from MMIO reads, or update selected fields without disturbing neighboring bits.
4. Hardware then interprets those bitfields as lane-specific PHY, CDR, VCO, adaptation, LBERT, TX, RX, and analog override state.

Because these macros are pure preprocessor constants, all executable behavior is in consumers outside this chunk.

## State And Data Effects

This chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or modify through register access helpers.

Visible state categories include:

- Lane training and receive alignment state: XAUI comma masks, LBERT synchronization/error count fields, statistic match/counter controls, and RX status counters.
- Clock/data recovery and PLL state: CDR phase detector controls, spread-spectrum on/off counters and gains, DPLL frequency/bounds, and CDR status fields.
- RX VCO calibration state: lane 1 status tail and lane 2 calibration control/time/status fields such as calibration mode, counter selection, settle/calibration timers, final counter value, too-fast indication, and up/correct flags.
- Adaptive equalization state: CTLE, VGA, attenuation, DFE tap thresholds/mu/status, error/data slicer offsets, adaptation reset, and TGG pattern/timing fields.
- Power-state and timing state: lane 2 TX and RX P0/P0S/P1/P2 fields, power-up timing fields, and TX/RX enable/reset/clock gating style bits.
- Analog override and measurement state: lane 1 digital-to-analog override outputs and analog TX/RX control fields for termination, equalization, power, ATB measurement, calibration DAC, slicer, squelch, and phase adjustment.

## Dependencies

- This header depends on C preprocessor inclusion by AMDGPU display/link code; it does not include other headers in this line range.
- The companion offset/address definitions live in the matching generated DPCS 4.2.0 offset header, likely adjacent to this file in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- The register names imply pairing with generated macros or tables that refer to the base register token `DPCSSYS_CR2_LANE{1,2}_...` and then select specific `__FIELD__SHIFT` and `__FIELD_MASK` macros.
- Consumers are expected to use AMD register access helpers that combine offset macros, masks, and shifts for read/modify/write operations. This chunk only supplies field geometry, not access policy or sequencing.
- Correct semantics also depend on the hardware register specification that generated this file. The source database for field meanings, reset values, access permissions, and reserved-bit rules is outside the repository slice visible here.

## Risks And Invariants

- The core invariant is exact generated bitfield fidelity. A one-bit change in a `__SHIFT` or `_MASK` macro can silently program the wrong hardware field while still compiling.
- Shift/mask pairs must stay coherent. For example, a field shifted by `0xa` should have a mask whose low set bit starts at bit 10; mismatches would break token-pasting field update helpers.
- Lane instance prefixes matter. Lane 1 and lane 2 register groups are structurally similar, but replacing `LANE1` with `LANE2` or copying values across the wrong register family can target the wrong physical lane.
- Reserved-field masks should not be treated as permission to write arbitrary values. They document occupied bit positions, but hardware may require preserved reset values.
- The chunk starts and ends mid-register, so local completeness checks will report false positives unless they account for neighboring chunks.
- Many registers are 16-bit shaped despite C macro values being ordinary integer constants with an `L` suffix. Consumers should avoid assuming 32-bit writable semantics just from the C literal type.
- This is generated code. Manual formatting changes, renamed tokens, or reordered suffixes can break consumers that rely on exact preprocessor names.

## Unresolved Cross-Chunk References

- Lines before 47705 contain the beginning of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_STAT_2`, including at least some field definitions whose mask/shift pairing is only partially visible here.
- Lines after 50067 contain the remaining fields for `DPCSSYS_CR2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` and later lane 2 register groups.
- The matching offset header is required to map these field definitions to numeric MMIO addresses.
- Runtime access ordering, polling loops, reset sequencing, and per-ASIC policy are implemented in other AMDGPU display/link sources and cannot be inferred from this macro-only chunk.
- Field reset values, read/write permissions, and side effects such as sticky status clearing or write-one-to-clear behavior are not represented by the shift/mask macros in this range.
