# Chunk Research: chunk_cd27b4fd5dfa_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 68827-71203

## Scope

This chunk is part of AMD NBIO 6.1 generated register field metadata for the DWC E12MP PHY X4 namespace. It contains C preprocessor macros only: each field is represented by a `__SHIFT` macro giving the least-significant bit position and a matching `_MASK` macro giving the bit mask within a 16-bit register image.

The range starts in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_DIG_RX_CDR_CDR_CTL_0` at its `DTB_SEL_MASK` and `RESERVED_15_11_MASK` definitions, then covers the remainder of the lane 2 RX CDR/adaptation/stat/analog sections. It then transitions into lane 3 and covers ASIC override/input/output fields, TX/RX power control, VCO calibration, RX CDR/adaptation/stat sections, and the start of lane 3 digital analog RX override/calibration fields. The range ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.

## APIs and Data Surface

The public API surface is a flat macro namespace:

- `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_*__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_*_MASK` macros for lane 2 fields.
- `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_*__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_*_MASK` macros for lane 3 fields.
- All values are integer constants with hexadecimal notation and an `L` suffix on masks.
- Register names are documented by generated `//DWC_...` comments immediately before each group.

The macros are consumed by code that constructs, extracts, or updates register bitfields, typically with patterns such as `(value << FIELD__SHIFT) & FIELD_MASK` or `(reg & FIELD_MASK) >> FIELD__SHIFT`. This header does not define register addresses, access functions, structs, enums, or inline helpers.

Major lane 2 register groups visible in this chunk:

- RX CDR and DPLL: `DIG_RX_CDR_CDR_CTL_1` through `_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, `DIG_RX_DPLL_FREQ_BOUND_0/1`.
- RX adaptation control and status: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset controls, ATT/VGA/CTLE/DFE tap status, VDAC offsets, slicer controls, error levels, and bypass offsets.
- RX statistic/pattern matching: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, and `STAT_CNT_0` through `_6`.
- Digital analog overrides/status: TX override, TX termination/equalization, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ controls, and `DIG_ANA_STATUS_0/1`.
- Analog TX/RX controls: TX measurement, power override, alternate bus, ATB, vboost, termination, iboost, clock override, misc, and RX ATB/DCC/power/cal mux/term/slicer/vreg controls.

Major lane 3 register groups visible in this chunk:

- ASIC lane/TX/RX override and raw ASIC input/output groups, including TX main/pre/post cursor control, RX adaptation controls, equalizer fields, RX CDR/VCO inputs, acknowledgements, LOS, valid, and adaptation status.
- TX power control: TX P-states `P0`, `P0S`, `P1`, `P2`, TX power-up timing registers, and TX LBERT control.
- RX power control and VCO calibration: RX P-states `P0`, `P0S`, `P1`, `P2`, RX power-up timing/control, VCO calibration controls/timers/status, RX XAUI comma mask, and RX LBERT status.
- RX CDR/DPLL/adaptation/stat blocks that mirror the lane 2 groups, but under the lane 3 prefix.
- Start of lane 3 digital analog override/calibration: TX override, TX termination/equalization, RX control/power/VCO/calibration, RX DAC control, and the start of RX DAC control override.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. The chunk continues lane 2 RX CDR definitions from a previous chunk.
2. It proceeds through lane 2 RX adaptation, statistic, digital analog, and analog register field groups.
3. It transitions to lane 3 at `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ASIC_LANE_OVRD_IN`.
4. It proceeds through lane 3 ASIC interface, TX/RX power management, RX VCO/CDR/adaptation/stat, and digital analog groups.
5. It stops before completing `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.

Any runtime sequencing, such as how firmware or the DRM driver programs power states, adaptation, CDR, VCO calibration, LBERT, or analog overrides, is outside this header and must be inferred from call sites that include this file and the companion address header.

## State and Bitfield Semantics

The chunk describes hardware state encoded in 16-bit register fields. State categories include:

- Clock/data recovery and spread-spectrum tracking: CDR control/status, DPLL frequency, frequency bounds, PHUG/FRUG gain/status, SSC on/off counters, and DPLL gain overrides.
- RX adaptation state: ATT, VGA, CTLE, DFE tap enable/configuration, adaptation thresholds, adaptation step sizes, reset bits, status done bits, adapted codes, slicer settings, VDAC offsets, and error slicer levels.
- Statistics and pattern matching: sample counters, match patterns/masks, counter enables, statistic/correlation source selectors, valid-loss clear/control bits, and calibration comparator clock controls.
- TX analog state: TX data/clock/refgen/serial/reset enables, data rate, divider enables, RX detect enable, termination code overrides, equalization attenuation/pre/post controls, vboost, iboost, loopback, ATB, and measurement routing.
- RX analog state: LOS/AFE/clock/CDR/deserializer power enables, RX adaptation and DFE tap enables, VCO startup/frequency tuning/override, calibration mux and comparator controls, DAC override, AFE ATT/VGA/CTLE, scope, slicer, IQ phase/sense, DCC, power override, term controls, and ATB/vreg measurement routing.
- Lane 3 ASIC-facing state: override enable bits, raw ASIC in/out mirrors, P-state fields, power-up timings, VCO calibration status, LBERT controls/errors, and RX alignment/mask controls.

Most groups reserve unused upper bits through `RESERVED_*` shift/mask macros. These reserved definitions are part of the generated ABI and allow callers to preserve or explicitly mask reserved bits if they build whole-register values.

## Dependencies

This chunk depends on the broader generated register header set:

- Companion address/offset definitions are expected in the related NBIO 6.1 address header; this file only gives shifts and masks.
- Callers need MMIO/register access helpers elsewhere in the AMDGPU DRM driver to read and write the physical registers.
- The macro naming convention must remain aligned with sibling generated headers and with lane 0/1/2/3 repeated blocks, because call sites may use generated names directly or through token-pasting helpers.
- Hardware semantics come from the DWC E12MP PHY and AMD NBIO register specification, not from this header.

## Risks

- This range is generated and highly repetitive; hand edits are high risk because a one-bit shift or mask typo can silently corrupt hardware programming.
- The chunk includes lane-replicated definitions. Copy/paste or generation mistakes between lane 2 and lane 3 would be difficult to notice by code review alone.
- The line range begins and ends mid-register group, so any standalone analysis of only this chunk is incomplete for the boundary registers.
- Reserved-bit masks are present and may be used by callers. Treating reserved fields as writable feature bits could cause undefined hardware behavior.
- Some field names expose low-level analog controls (`VCO`, `CDR`, `DFE`, `SLICER`, `IBOOST`, `VBOOST`, `ATB`). Incorrect values could affect link training, stability, power sequencing, or diagnostics.
- The macros have no type checking. Misusing a lane 2 mask with a lane 3 address, or using a mask without the corresponding shift, will compile.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_DIG_RX_CDR_CDR_CTL_0` starts before this range. Lines 68827-68828 contain only its final masks, while the field comments and shift definitions are in the previous chunk.
- `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD` continues after this range. Lines 71200-71203 include the register comment, two shifts, and the `RX_CAL_DAC_CTRL_OVRD_MASK`; the `RESERVED_15_1_MASK` and following lane 3 analog RX groups are in the next chunk.
- The lane 2 section itself likely started in earlier chunks and may have prior ASIC/power/VCO/LBERT definitions not visible here.
- The lane 3 analog RX section continues after this range with DAC selector, AFE, scope, slicer, IQ, status, and analog register groups by analogy with the lane 2 block.
- Actual register offsets, register access paths, and call-site usage are outside this chunk.
