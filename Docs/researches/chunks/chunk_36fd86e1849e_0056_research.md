# Chunk Research: chunk_36fd86e1849e_0056

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 134418-136805

## Scope

This chunk is a generated-style C preprocessor register bitfield header slice for AMD DCN 3.2 C20 PHY CR2 registers. It contains only `#define` constants and register-block comments; there are no functions, structs, includes, conditional compilation blocks, or executable statements in this range.

The slice begins in the middle of the `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01` mask definitions and then covers a large contiguous set of `C20_PHY_CR2_LANE3` Lane3 digital/analog TX and RX field definitions. It ends inside `C20_PHY_CR2_LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL`, after shift definitions and before any visible mask definitions for that register.

Observed macro volume in the requested range:

- 2,388 `#define` lines.
- 1,085 field macros ending in `__SHIFT`.
- 1,088 field macros ending in `_MASK`.
- The remaining define lines are partial-boundary or naming-pattern variants that do not fit those two simple suffix checks.

## APIs And Exposed Constants

The public API surface of this chunk is the macro namespace used by AMD display/PHY register programming code. Each field is generally represented by a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`: the low bit position of the field.
- `<REGISTER>__<FIELD>_MASK`: the mask covering the field bits in the register.

All visible masks use hexadecimal integer literals with an `L` suffix, and all visible fields are 16-bit-wide register fields or subfields. Most blocks are introduced by comments of the form `//C20_PHY_CR2_...`, which act as register names rather than documentation.

Major register families visible in this chunk:

- `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01` through `CREG11`, plus `CREG0_OVRD` and `CREG1_OVRD`, for Lane2 RX analog control/status fields.
- `C20_PHY_CR2_LANE3_DIG_ASIC_LANE_*`, `ASIC_TX_*`, and `ASIC_RX_*`, defining Lane3 ASIC-side override, input, output, loopback, rate, reset, power, clock, equalization, and miscellaneous control fields.
- `C20_PHY_CR2_LANE3_DIG_TX_PWRCTL_*`, `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, and `TX_FIFO_CTL`, covering Lane3 TX power states, timing, status counters, DCC calibration, clock alignment, loopback/BERT, and FIFO controls.
- `C20_PHY_CR2_LANE3_DIG_ANA_XF_TX_*`, including TX override outputs, termination-code override outputs, DCC control/calibration fields, EQ override/status fields, status input fields, and TX analog `CREG00` through `CREG05` plus override registers.
- `C20_PHY_CR2_LANE3_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_LBERT_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*`, covering RX power states, VCO calibration, BERT error reporting, CDR/DPLL control and status, adaptation/equalization state, slicer/DFE offsets, fast flags, SSM controls, and RX statistics/counters.

## Control Flow

There is no runtime control flow in this chunk. The control semantics are encoded indirectly through bitfield names used by downstream register write/read helpers.

Notable control-style fields visible here include:

- Override-enable patterns such as `OVRD`, `OVRD_EN`, `OVRD_*`, and paired register values such as `*_REG`. These imply software can force PHY behavior rather than allowing hardware state machines to own it.
- Power-state controls in `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2` and `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`.
- Start, done, reset, enable, and abort/status bits such as `START_SSM`, `SSM_DONE`, `ADPT_RESET`, `RESET_CDR`, `RUN_CAL`, `COMP_CLK_EN`, `STAT_CLK_EN`, and `LBERT_EN`.
- Status/counter readout fields such as `STAT_CNT_*`, `SMPL_CNT1*`, `VCO_CAL_CODE`, `FSM_STATE`, `CDR_FREQ`, and adaptation status values.

Downstream code is expected to combine `__SHIFT` and `_MASK` constants to form bitfield values, usually through AMD register macros such as field-prep or masked write helpers defined outside this chunk.

## State And Data Model

The data model is a flat macro map from generated register/field names to numeric bit positions and bit masks. The file does not store mutable state, but the macros describe hardware state in the PHY:

- TX state: serializer/driver controls, FIR/equalization levels, DCC offsets, termination codes, TX power state timing, FIFO mode, clock alignment, and TX status/stat counters.
- RX state: CDR/VCO calibration parameters, DPLL frequency and bounds, RX power-state timing, adaptation controller configuration, CTLE/VGA/DFE status, slicer offsets, SSM sequencing, signal-detect controls, and RX statistic counters.
- Analog bridge state: `DIG_ANA_XF_*` fields expose digital-to-analog cross-interface controls, override controls, analog configuration registers, measurement muxes, ATB/test hooks, and power/termination settings.
- Reserved fields are explicitly named in many registers, e.g. `RESERVED_15_14`, `RESERVED_12_10`, or `RESERVED_15_0`; downstream code should generally preserve these bits unless hardware documentation says otherwise.

The field layout pattern is internally consistent: masks correspond to contiguous bit ranges at the stated shifts, with 16-bit masks such as `0xFFFFL` for full-register reserved fields and narrower masks like `0x0001L`, `0x00FFL`, `0x7FFFL`, or `0x8000L` for single and multi-bit fields.

## Dependencies

This chunk has no local include dependencies and declares no symbols requiring linkage. Its dependencies are contextual:

- Register address definitions for the same `C20_PHY_CR2_*` registers are expected elsewhere, likely in a companion offset/header file.
- Downstream AMD DRM/DCN code must include this header and use these constants with register access helpers capable of shifting, masking, and preserving unrelated fields.
- The macro names are tied to AMD hardware documentation or generated register databases. Any manual modification risks desynchronizing driver bit programming from the hardware layout.
- Adjacent chunks are required for full register definitions at the boundaries: this chunk starts after the shift definitions and early masks for `LANE2...CREG01`, and ends before the complete `LANE3...RX_STAT_CAL_COMP_CLK_CTL` definition is visible.

## Risks

- Boundary incompleteness: line 134418 starts with masks for `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01`; the corresponding comment and `__SHIFT` macros are outside this chunk. Line 136805 ends after `C20_PHY_CR2_LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL__RESERVED_15_8__SHIFT`; the matching masks for this register are not visible here.
- Generated-header fragility: these constants are likely consumed by generated or table-driven AMD register code. Renaming, reformatting, or changing literal values would be a high-risk ABI-like source change for the driver.
- Reserved-bit exposure: reserved masks are defined like ordinary fields. Callers can accidentally write reserved bits if they treat every visible macro as safe to program.
- Override-field hazards: many fields can override PHY analog, power, CDR, DFE, EQ, and loopback behavior. Incorrect use can break link training, calibration, signal detection, or power sequencing.
- Lane specificity: this chunk is mostly Lane3 after the Lane2 tail. Copying Lane3 constants into Lane0/Lane1/Lane2 code by name substitution would need validation against the corresponding lane blocks.
- Typographical generated names: at least one visible field name uses `NUN_BIN_STEPS` rather than the more expected `NUM_BIN_STEPS`. Consumers must use the exact generated identifier.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR2_LANE2_DIG_ANA_XF_RX_ANA_CREG01` is outside this range. The visible lines only include later masks: `RX_ANA_OVRD_PWRON_MASK` through `RX_ANA_MEAS_ATB_CAL_MUX_I_MASK`.
- Full Lane2 RX analog context before `CREG02` is outside this chunk; the report cannot verify whether the Lane2 `CREG01` shift/mask pairs are complete across the previous chunk boundary.
- `C20_PHY_CR2_LANE3_DIG_RX_STAT_CAL_COMP_CLK_CTL` is incomplete in this range. Only shift definitions for `PRECHRGE_CNT`, `REF_DIV_CNT`, `DIV1_CLK_SEL`, `COMP_CLK_EN`, and `RESERVED_15_8` are visible.
- Register address/base-offset macros are not present in this slice, so the physical MMIO locations for these masks must be resolved from other headers.
- Runtime users of these macros are not visible in this chunk; safety of particular fields depends on call sites and hardware sequencing code elsewhere in the AMD DRM/DCN driver.
