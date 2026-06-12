# Chunk Research: chunk_ba983fe18ec6_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 68743-71131

## Scope

This chunk is a generated DCN 3.2.0 register shift/mask header slice. It contains C preprocessor constants for C20 PHY CR0 bitfields, mostly for Lane3 analog TX/RX, ASIC RX, RX power/control/adaptation/statistics, and the beginning of RAWLANE0 TX PCS fields. The range is data-only macro content: no functions, structs, enums, inline helpers, conditionals, or runtime statements are defined here.

The requested line window starts inside the `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` block after its shift macros, so only the tail mask macro for that register is visible at line 68743 before the next complete register block begins. The window ends inside `C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_2`; the following `OVRD_IN_3` and `IN_0` blocks begin after this chunk.

## APIs And Data Defined

The public API surface is a set of `#define` constants named with the pattern:

- `C20_PHY_CR0_<block>__<field>__SHIFT` for bit positions.
- `C20_PHY_CR0_<block>__<field>_MASK` for bit masks.

Within this range there are 2,171 visible `#define` lines, 218 register comment delimiters, 1,087 shift macros, and 1,084 mask macros. The shift/mask count imbalance is caused by chunk boundaries: the first visible line is a mask belonging to a register whose shifts are in the previous chunk, and the final visible block has its shifts and masks inside this chunk but later sibling blocks continue outside the range.

Major register families visible in this chunk include:

- Lane3 analog TX DCC/equalization/status/CREG fields: TX DCC calibration control/data/range, static EQ override/output fields, TX analog status in/out, and TX `ANA_CREG00` through `ANA_CREG05` plus override registers.
- Lane3 ASIC RX override and normal input/output fields: RX power state, rate, reset, DFE enable, term control, signal detect, VCO, EQ controls, PMA enable, adaptation requests, and CDR/VCO ASIC inputs.
- Lane3 RX power control and VCO calibration: P-state registers for P0/P0S/P1/P2, RX power-up timing, RX control/status, VCO calibration controls, calibration timing, and VCO status outputs.
- Lane3 RX CDR, DPLL, LBERT, and adaptation controls: CDR control/status, DPLL frequency bounds, adaptation configuration registers, reset adaptation controls, ATT/VGA/CTLE/DFE status, slicer/DCC offsets, fast flags, and SSM state/final-code fields.
- Lane3 RX statistics and IQC controls: load values, data masks, match controls, statistic controls/counters, sample counters, stop controls, calibration compare clock control, IQC reset/config/status.
- Lane3 analog RX transfer/interface fields: RX control and power override outputs, signal-detect calibration, VCO override outputs, calibration selectors, DAC controls, AFE overrides, scope/slicer/IQ/IQC controls, loopback, sampler selection, termination code outputs, RX analog status in/out, and RX `ANA_CREG00` through `ANA_CREG11`.
- RAWLANE0 TX PCS start: lane loopback/link override fields, direct lane input fields, and PCS override input fields for reset/request, P-state/LPD/data/invert/clock/beacon/MPLL, and the start of PLL/detect/recalibration controls.

All visible masks are compile-time constants with `L` suffixes and mostly describe 16-bit register fields. Reserved fields are explicitly represented, such as `RESERVED_15_14_MASK`, which preserves full register layout for generated field tables and read-modify-write helper macros.

## Control Flow

There is no executable control flow in this chunk. The macros are consumed by AMD display driver code at compile time through token-pasting register-table macros and register access helpers.

The typical consuming flow is:

1. A DCN 3.2 source file includes `dcn_3_2_0_offset.h` and this matching `dcn_3_2_0_sh_mask.h`.
2. Register-table macros name a hardware register and paste that name into the matching offset, shift, and mask symbols.
3. MMIO helper code uses the offset header to address a register, then uses this header's `__SHIFT` and `_MASK` constants to pack, extract, or update individual fields.
4. Runtime display, PHY, clock, IRQ, DMUB, GPIO, or resource-management code indirectly changes hardware behavior by writing values formed from these constants.

Because this chunk is only a field-definition slice, it changes control flow only indirectly. A wrong shift or mask can make otherwise valid runtime code update the wrong bit, preserve the wrong reserved bits, or misread status from C20 PHY RX/TX/PCS state machines.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes itself. Its constants describe hardware state layout for downstream MMIO operations.

Hardware state represented by this range includes:

- Lane3 TX analog calibration and equalization state, including DCC calibration enable/control/data, EQ pre/post settings, pull direction/enable masks, clock/reset/data enable state, loopback, VCM hold, regulator, oscillator, and ATB/JTAG/test fields.
- Lane3 RX override state for reset, power state, rate, termination, DFE, adaptation, CDR/VCO, signal detect, PMA enable, and EQ controls.
- RX power sequencing state across P0/P0S/P1/P2, including data enable, PLL selection, power-down flags, term/vref/gen modes, wait/delay fields, and control/status bits.
- RX adaptation state such as ATT, VGA, CTLE, DFE tap values, slicer levels, DCC IDAC offsets, bypass/data/phase/common-mode offsets, and SSM final codes.
- RX statistics collection state for match masks, statistic counters, sample counters, stop controls, load values, and calibration compare clock controls.
- RX analog interface state for AFE, scope, slicer, IQ/IQC, loopback, sampler selection, termination-code outputs, VCO/power override outputs, and analog CREG fields.
- RAWLANE0 TX PCS loopback, lane link number, reset/request, P-state, LPD, data enable, inversion, clock-ready, beacon, MPLL, master PLL state, detect-RX request, deskew, and recalibration override bits.

The most important data invariant is that each `__SHIFT` value must match the low bit of its corresponding `_MASK`. Multi-bit fields such as data-rate, P-state, EQ tap, DFE, VCO, or adaptation-code fields rely on exact mask widths, while single-bit override-enable flags rely on exact bit position pairing.

## Dependencies

- This header pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which supplies register offsets and base indexes for the same DCN 3.2.0 register names.
- Direct include sites found in this repository include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and DCN32 GPIO factory/translate files.
- Runtime access depends on AMD display MMIO/register-update helper macros that combine offset, shift, and mask constants. This chunk does not define those helper APIs.
- Register naming and field semantics depend on the generated ASIC register database for DCN 3.2.0/C20 PHY. The source generator is not visible in this chunk.
- Neighbor chunks in the same header define the preceding TX DCC fields, later RAWLANE0 TX PCS fields, other raw lanes, other PHY instances, and the include guard closure.

## Risks And Invariants

- Generated-register-map fidelity is the primary risk. Changing any numeric shift or mask can silently corrupt hardware programming while still compiling.
- The macro names are part of the API. Register access code commonly uses token pasting, so renaming a field or changing suffix order can break builds even when the value is unchanged.
- Reserved masks are not disposable documentation. They describe bits that read-modify-write paths may need to preserve or deliberately avoid.
- Many override fields occur as value bit plus `*_OVRD_EN` bit pairs. Mixing these pairs, or setting a value without its override enable, changes hardware behavior differently from the apparent software value.
- Status/output macros and override/input macros have similar names, for example `STAT_EQ_OVRD`, `STAT_EQ_OUT`, `OVRD_IN`, `ASIC_IN`, and `ASIC_OUT`. Copying fields between these families can target the wrong direction of the PHY interface.
- Lane and raw-lane prefixes are meaningful. This chunk moves from `LANE3` fields to `RAWLANE0` fields near the end; consumers must not assume the whole range belongs to one lane namespace.
- Several calibration and adaptation fields are multi-bit numeric controls rather than booleans. Incorrect masks for DCC, VCO, DFE, slicer, CDR, or SSM fields can produce out-of-range hardware values.
- Chunk-local validation can report false mismatches because this line range starts and ends in the middle of generated register groups.

## Unresolved Cross-Chunk References

- The `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN` block begins before line 68743; its shift macros and first mask are outside this chunk.
- The `C20_PHY_CR0_RAWLANE0_DIG_TX_PCS_XF_OVRD_IN_2` family continues into later generated RAWLANE0 PCS blocks after line 71131, including `OVRD_IN_3` and direct PCS input/status fields.
- The matching offset definitions for all visible register names are outside this chunk in `dcn_3_2_0_offset.h`; absolute MMIO addresses cannot be verified from this report alone.
- The source code that decides when to program these PHY fields is outside the header, primarily in DCN32 resource, clock, IRQ, DMUB, GPIO, PHY/link, and register helper code.
- Other chunks are needed to compare Lane3 against Lane0/Lane1/Lane2 or RAWLANE1+ definitions and determine whether differences are intentional ASIC variation or generator inconsistencies.
