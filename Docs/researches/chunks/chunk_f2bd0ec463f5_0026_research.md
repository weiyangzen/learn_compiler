# Chunk Research: chunk_f2bd0ec463f5_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 61582-63958

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header slice. It contains only preprocessor constants: 2,183 `#define`s, all following the `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` naming contract, plus 194 `//REGISTER` grouping comments. There are no functions, types, executable statements, include directives, or preprocessor conditionals introduced inside the requested range.

The range starts inside `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_VCO_OVRD_OUT_0`, so the first visible lines provide only the later shift definitions and the mask definitions for that register. The corresponding register comment and the earlier shift definitions are in the previous chunk. The range ends inside `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG`; several mask definitions for that final register continue after line 63958.

The visible register groups cover the end of lane 0 RX analog crossbar definitions, then a large run of C20 PHY CR0 lane 1 TX and RX definitions. The chunk can be read as field metadata for MMIO or indirect PHY register access, not as direct hardware programming logic.

## APIs And Data Contract

The API surface is the set of C preprocessor names consumed by register helper macros elsewhere in the AMD GPU driver. For each field, this file exposes:

- `REGISTER__FIELD__SHIFT`: the low-bit position of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK`: the already-shifted bit mask for `FIELD`.

Representative examples in this chunk include:

- `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_CAL_0__RX_ANA_CAL_MUXA_SEL__SHIFT` and `_MASK`, defining a lane 0 RX analog calibration mux field.
- `C20_PHY_CR0_LANE1_DIG_ASIC_TX_OVRD_IN_0__RESET_OVRD_VAL__SHIFT` and `_MASK`, defining a lane 1 ASIC-to-TX override value bit.
- `C20_PHY_CR0_LANE1_DIG_RX_PWRCTL_RX_CTL__RX_CLK_EN__SHIFT` and `_MASK`, defining a lane 1 RX clock-enable field.
- `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3__DFE_EN__SHIFT` and `_MASK`, defining a lane 1 RX adaptation DFE-enable field.

The constants are expected to be used through token-pasting helpers rather than hand-coded bit arithmetic. Nearby AMD infrastructure includes patterns such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN(reg, field)`, and `CGS_REG_FIELD_SHIFT/MASK`, which assemble names in the same `reg##__##field` shape. The contract is therefore both textual and numeric: a typo in either the register/field token or the mask/shift value breaks register helper expansion or corrupts bitfield packing.

## Register Families Covered

The first part of the chunk finishes lane 0 RX analog crossbar metadata:

- RX CDR/VCO override output fields, including CDR VCO enable, startup, VCO counter power-down, enable, clock, VCO configuration, and frequency tune override fields.
- RX calibration and DAC fields, including calibration muxes, low-pass bypass, slicer calibration, VDAC range selection, DAC control, DCC calibration DAC range, and DAC control selection/override.
- RX AFE override fields for attenuation, VGA gain, AFE rate, CTLE pole/boost, bias, VCM adjustment, and additional TIA/zero controls.
- RX scope, slicer, IQ/IQC bypass and data override controls, sampling selection, termination-code override controls, status outputs, status inputs, and analog CREG fields.

The middle of the chunk switches to lane 1 TX-facing metadata:

- Lane-level ASIC override and loopback fields, including TX-to-RX serial loopback, RX-to-TX parallel loopback, transceiver mode, and enable fields.
- ASIC TX override inputs and ASIC input/output state fields for clock ready, reset, invert, data enable, request, low-power detect, P-state, DCC enable, common-mode controls, EQ controls, serializer enables, and rate settings.
- TX power-control P-state registers for P0, P0S, P1, and P2, plus TX power-up timing, control, and status fields.
- TX DCC, statistic/counter, clock-align, LBERT pattern, level calculation, FIFO, and analog crossbar TX override/status fields.
- TX analog CREG fields and override fields, including DCC configuration/calibration controls, EQ status/override fields, termination-code override fields, and regulator/slew-related controls.

The last part of the chunk switches to lane 1 RX-facing metadata:

- ASIC RX override inputs and ASIC input/output state fields for reset, invert, data enable, request, low-power detect, P-state, DFE bypass, signal-detect, VCO, EQ, slicer, VGA, CTLE, DFE taps, and electrical-idle related controls.
- RX power-control P-state registers for P0, P0S, P1, and P2, RX power-up timing, RX control, and RX status.
- RX VCO calibration control, timing, and status registers.
- RX LBERT control/error fields.
- RX CDR and DPLL fields for SSC thresholds/counters, DPLL gain override, PHUG/FRUG values, DPLL frequency, and frequency bounds.
- RX adaptation-control configuration fields for adaptation wait/timing, CTLE/VGA/ATT/DFE thresholds, adaptation enable masks, DFE tap adaptation parameters, and reset bits.

## Control Flow

There is no local control flow. Runtime behavior is created when other driver code includes this header and passes register and field tokens to register access helpers. Typical control flow outside this chunk is:

1. A hardware-management function selects a DCN 3.2 register block and a target register.
2. A helper macro expands a field token into this header's `__SHIFT` and `_MASK` constants.
3. The helper reads, writes, or read-modify-writes the hardware register by applying the mask and shift.
4. Hardware side effects occur in the PHY, TX, RX, calibration, power, CDR, DPLL, or adaptation block represented by the selected register.

This chunk therefore supplies compile-time bitfield metadata for control flows implemented elsewhere. It does not define ordering, polling loops, delays, reset sequencing, or error handling.

## State And Semantics

The state represented here is hardware register layout, not software storage. Each macro maps a named hardware field to a bit position and mask. Many masks are 16-bit fields with `L` suffix values such as `0x0001L`, `0x00FFL`, or `0xFFFFL`, consistent with the C20 PHY lane register groups visible in this range.

Several field names indicate semantics with direct hardware side effects when consumers write the corresponding register:

- `*_OVRD_EN` fields gate whether an override value is active.
- `*_OVRD_VAL` fields carry the value applied when the override is enabled.
- `PSTATE`, `PWRUP_TIME`, `PWR_GOOD`, `CLK_EN`, and reset fields participate in power and clock sequencing.
- `CAL_*`, `DCC_*`, `VCO_CAL_*`, `CDR_*`, `DPLL_*`, and `ADPTCTL_*` fields drive calibration, clock/data recovery, PLL, and adaptation behavior.
- `*_STATUS`, `*_STAT_*`, `*_ERR`, and `*_DONE` fields are readback or status/counter fields rather than configuration fields.

The masks and shifts are tightly paired. For example, a field with shift `0xa` and mask `0x1C00L` relies on consumers shifting the raw field value before applying the already-positioned mask. A mismatch between paired macros can cause adjacent hardware bits to be overwritten or decoded incorrectly.

## Dependencies

The chunk depends on the surrounding header structure for include guards, licensing, and address-block context. The file-level guard `_dcn_3_2_0_SH_MASK_HEADER` and earlier register groups are outside the requested range.

Visible and inferred consumers include AMD display and CGS register helpers that use token-pasting conventions:

- `REG_SET`, `REG_SET_N`, `REG_GET`, `FN`, and `FD` style helpers in AMD display code.
- `CGS_REG_FIELD_SHIFT`, `CGS_REG_FIELD_MASK`, `CGS_REG_SET_FIELD`, and `CGS_REG_GET_FIELD` style helpers in common AMD GPU infrastructure.
- DCN 3.2 display sources that include `dcn/dcn_3_2_0_sh_mask.h`, such as DMUB/DCN register access code.

This header also has an implicit dependency on matching address-definition headers that provide the register addresses or indices. This chunk only defines field positions and masks; it does not define `mm*`, `ix*`, or base-address constants for the registers.

The same macro families appear in the DPCS 4.2.3 shift/mask header, indicating duplicated generated register metadata across related ASIC register namespaces. Cross-file consistency may matter for shared PHY programming code, but this chunk alone cannot establish which consumers select the DCN versus DPCS version.

## Risks And Edge Cases

- The chunk begins in the middle of `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_VCO_OVRD_OUT_0`; chunk-local analysis lacks that group's first shift definitions unless the previous chunk is merged.
- The chunk ends in the middle of `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG`; the remaining mask definitions, including later reset fields and reserved bits, continue in the next chunk.
- Because the header is generated, manual edits to one macro can create silent hardware register corruption. There are no local compile-time assertions proving that masks match shifts or that reserved bits are preserved.
- Reserved fields are explicitly named and masked. Consumers should avoid writing nonzero values into reserved regions unless a hardware sequence from another source requires it.
- Override-enable/value pairs must be programmed coherently. Enabling an override without the intended paired value, or clearing an override while stale values remain, can affect PHY reset, data enable, CDR/VCO, EQ, or calibration state.
- Power-state, reset, clock-enable, calibration, CDR/DPLL, and adaptation fields likely require sequencing constraints not expressed in this header. The risk is in consumer code that treats these masks as independent toggles.
- Several status fields share names such as `DONE`, `PWR_GOOD`, `ACK`, `ERR`, `STATE`, and adaptation codes. Correct interpretation may depend on whether the hardware register is read-only, sticky, self-clearing, or write-one-to-clear, none of which is encoded by these macros.
- Field widths vary from single-bit flags to full 16-bit fields. Passing out-of-range values to register helper macros may truncate into the mask; whether helpers validate values is outside this chunk.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `C20_PHY_CR0_LANE0_DIG_ANA_XF_RX_VCO_OVRD_OUT_0` group comment and its first shift definitions: `RX_ANA_CDR_VCO_EN`, `RX_ANA_CDR_VCO_EN_OVRD_EN`, `RX_ANA_CDR_STARTUP`, `RX_ANA_CDR_STARTUP_OVRD_EN`, and `RX_ANA_VCO_CNTR_PD`.
- The next chunk is needed for the remaining `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG` masks, including `RST_ADPT_AFE_BIAS_TIA_MASK` and the reserved high-bit mask visible just after this range.
- Address definitions for these registers are not in this chunk. The paired address header or generated register offset section is needed to know where each field is accessed.
- Consumer code that applies these fields is outside the chunk. Runtime sequencing for TX/RX power state changes, calibration, CDR/DPLL setup, loopback, LBERT, and adaptation reset cannot be proven from this range alone.
- The generator or authoritative hardware register specification that produced this header is not visible here, so field meaning beyond the encoded names and bit positions remains externally defined.
