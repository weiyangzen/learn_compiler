# Chunk Research: chunk_03a5323ffaa5_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 41620-43995

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header section. It contains only preprocessor constants for Synopsys `DWC_E12MP_PHY_X4_NS_X4_0` PCIe PHY lane registers: `__SHIFT` bit positions and `_MASK` bit ranges, mostly for 16-bit PHY registers. There are no C functions, structs, enums, conditionals, or executable statements.

The slice starts inside `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` with the mask half of that register group, covers the rest of `LANE0` RX adaptation/stat/analog definitions, then covers the beginning and middle of `LANE1` through `LANE1_ANA_TX_ALT_BUS`. It ends before the final two masks for that `ALT_BUS` group and before later lane 1 analog TX/RX groups.

## APIs and Macro Surface

The API surface is the macro namespace consumed by AMDGPU register access code and generated register helper macros. Callers combine companion address macros with these field names to encode register writes and decode register reads.

- Lines 41620-41756 finish `LANE0_DIG_RX_ADPTCTL` fields. These include DFE adaptation step-size masks from `ADPT_CFG_8`, error slicer initialization, reset bits for ATT/VGA/CTLE/TAP1 adaptation, adaptation status fields for ATT, VGA, CTLE, DFE taps 1-5, VDAC offsets for even/odd high/low data/error/bypass paths, slicer control, and error slicer level fields.
- Lines 41757-41906 define `LANE0_DIG_RX_STAT` control and result fields: load/start, data mask, pattern match controls, statistic source/correlation selection, counter enables, sample count, statistic counters 0-6, comparator clock control, additional match controls, and counter selection.
- Lines 41907-42171 expose `LANE0_DIG_ANA` digital-to-analog override/status registers. These cover TX override outputs, TX termination and equalization overrides, RX control/power/VCO overrides, RX calibration DAC/mux controls, AFE attenuation/VGA/CTLE, scope, slicer controls, IQ phase/sense controls, self-clear disables, analog update enables, and analog status readback.
- Lines 42172-42538 expose lower-level `LANE0_ANA` TX/RX analog control masks: TX override measurement, power override, alternate bus, ATB selectors, vboost, termination code, iboost, override clock, miscellaneous TX controls, RX ATB/IQ skew, DCC override, RX power controls, register-reference/measurement muxing, CDR/AFE, calibration muxes, termination, slicer, and ATB/VREG controls.
- Lines 42539-42862 begin `LANE1_DIG_ASIC` lane interface and override/ASIC signal definitions. These include lane loopback enables, TX/RX override inputs and outputs, TX/RX ASIC input mirrors, RX equalization override and ASIC fields, CDR/VCO ASIC input fields, and RX override equalization extensions.
- Lines 42863-43297 define `LANE1` TX/RX power, LBERT, VCO calibration, CDR, DPLL, and frequency bound fields. The repeated TX and RX P-state groups (`P0`, `P0S`, `P1`, `P2`) expose analog and digital enable/reset bits; timing groups expose power-up delays; status groups expose VCO FSM/frequency/counter state.
- Lines 43298-43677 define `LANE1_DIG_RX_ADPTCTL` and `LANE1_DIG_RX_STAT`, mirroring the lane 0 adaptation and statistic pattern with lane 1 prefixes.
- Lines 43678-43995 define `LANE1_DIG_ANA` override/status fields and the first three `LANE1_ANA_TX_*` groups: TX override measurement, TX power override, and most of TX alternate bus.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. Compile-time data flow is token based:

1. Driver code selects a register field by name.
2. Register helper macros concatenate the register and field tokens to this header's `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
3. The shift/mask pair is used to place a software value into the correct hardware bit range or extract a value from a raw MMIO register read.

Most register groups are regular pairs: all fields first get `__SHIFT` defines, followed by matching `_MASK` defines. The chunk also contains many repeated lane 0/lane 1 layouts, where identical field semantics are distinguished only by the `LANE0` or `LANE1` token.

## State Represented

The state represented here is hardware register state, not C object state:

- RX adaptation state: adaptation startup, step sizes, reset bits, ATT/VGA/CTLE/DFE status codes, DFE tap values, slicer levels, VDAC offsets, and bypass/error paths.
- RX statistic state: pattern masks, comparator settings, statistic source selection, sample counters, statistic counters, valid-loss handling, clock enables, and correlation controls.
- TX/RX lane interface state: ASIC-side request/acknowledge, reset, invert, data-enable, power-state, rate, width, loopback, RX detect, equalization, and override-enable fields.
- Power management state: TX/RX P-state enables, analog power sequencing, VCO/DPLL reset and calibration controls, power-up timing values, fast-wait bypasses, and low-power disable controls.
- PHY calibration and analog state: VCO calibration controls/status, CDR phase/frequency gain controls, DPLL frequency bounds, analog AFE/VGA/CTLE controls, calibration muxes and DACs, scope/slicer/IQ controls, termination, vboost, iboost, alternate test bus, and measurement controls.
- Diagnostic/readback state: LBERT mode/error counters, analog status bits, VCO FSM/final counter flags, RX loss-of-signal, calibration result, and scope data.

## Dependencies

This header depends on companion NBIO 6.1 register address/default headers, including the address symbols and reset defaults for the same `DWC_E12MP_PHY_X4_NS_X4_0` lane registers. The chunk is meaningful only with the AMDGPU/NBIO register access infrastructure that maps these generated names to MMIO addresses and uses shift/mask pairs consistently.

The visible definitions also depend on adjacent generated sections for complete register groups and for repeated lane patterns. Lane 1 mirrors many lane 0 groups, so comparing across chunks is useful for detecting generation drift or lane-specific omissions.

## Risks and Edge Cases

- Boundary incompleteness: line 41620 starts after the `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` `__SHIFT` constants, and line 43995 stops before all masks for `LANE1_ANA_TX_ALT_BUS`.
- Generated macro drift: these constants must match the hardware register specification and companion address header. Manual edits can compile cleanly while programming the wrong PHY bit.
- Pairing assumptions: register helper macros usually expect both `__SHIFT` and `_MASK` symbols. Missing one half, changing a suffix, or crossing a chunk boundary without the paired macro can break token concatenation.
- Repeated-lane consistency: lane 0 and lane 1 groups are nearly identical but not textually adjacent for the whole file. A generation error could affect only one lane and be hard to catch by local inspection.
- Reserved-bit handling: many groups expose `RESERVED_*` masks. Callers should avoid writing reserved fields unless the generated programming sequence explicitly requires preserving or clearing them.
- Width assumptions: masks mostly use 16-bit values with `L` suffixes. Callers should still treat them through the register helper layer to avoid signedness or field-width mistakes in ad hoc arithmetic.
- Hardware sequencing sensitivity: power, reset, VCO calibration, CDR, DFE adaptation, and self-clear-disable fields likely have ordering requirements outside this header. The masks alone do not document safe sequencing.

## Unresolved Cross-Chunk References

- `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` begins in the previous chunk at lines 41613-41619 with the missing shift definitions for `DFE1_MU` through `DFE5_MU` and `RESERVED_15_15`.
- Earlier `LANE0` digital ASIC, TX/RX power, VCO calibration, CDR/DPLL, and the first adaptation config groups are outside this range and are needed for a full lane 0 lifecycle view.
- `LANE1_ANA_TX_ALT_BUS` continues after this range at lines 43996-43997 with `jtag_data_reg_MASK` and `RESERVED_15_8_MASK`.
- Later chunks continue `LANE1_ANA_TX_ATB1`, `ATB2`, vboost, termination, iboost, TX/RX misc, RX calibration, termination, slicer, and ATB/VREG groups.
- Companion NBIO 6.1 address and default headers are required to map these field macros to concrete MMIO offsets and reset values.
