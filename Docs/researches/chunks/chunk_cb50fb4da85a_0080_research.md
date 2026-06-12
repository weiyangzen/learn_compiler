# Chunk Research: chunk_cb50fb4da85a_0080

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 192916-195303

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask register-field header. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for C20 PHY CR4 lane register fields. There are no functions, structs, enums, includes, executable statements, or control-flow constructs in this range.

The slice starts inside `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_STAT_EQ_OVRD_0`, with only the tail `_MASK` definitions visible. It then covers lane 0 TX analog status/output/control, lane 0 RX override/ASIC/power/calibration/adaptation/stat/IQ/calibration/analog-control groups, and the beginning of lane 1 ASIC lane/TX override groups. It ends inside `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_5`, after the first four masks of that register; the remaining masks continue after the requested range.

## APIs And Data Defined

- The public API surface is a generated macro set following `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range has 2,173 `#define` lines: 1,088 shift constants and 1,085 mask constants across 215 visible register comment blocks. The mismatch is expected because the line range begins and ends inside register groups.
- Lane 0 TX analog fields include TX EQ override/output state, post/pre cursor fields, leg pull direction/enable fields, TX analog status input bits, TX analog CREG00-CREG05 controls, and reserved TX analog override registers.
- Lane 0 RX ASIC override and ASIC interface fields include reset, invert, data enable, request, low-power, pstate, rate, width, reference/VCO load values, clock enable, data-path swap/invert, signal-detect, VCO, equalization, lane mux, DFE, slicer, CTLE, VGA, and CDR-related control/status fields.
- Lane 0 RX power-control fields define pstate P0/P0S/P1/P2 analog and digital power bits, power-up timing fields, global RX control bits, and power status bits.
- Lane 0 RX VCO/CDR/DPLL/adaptation fields define VCO calibration controls and status, LBERT control/error fields, CDR control/status, DPLL frequency/bounds, adaptation configuration registers, adaptation reset, fast flags, SSM configuration, slicer/DFE offset controls, and DFE tap/status readbacks.
- Lane 0 RX statistics and IQ correction fields define load values, data masks, match controls, statistic controls/counts, sample counters, stop controls, comparator clock control, IQC reset/config/status, and extended load values.
- Lane 0 analog RX transfer fields include RX control/power override outputs, signal detect calibration, VCO override outputs, RX calibration controls, VDAC range, DAC controls, AFE override inputs, scope/slicer controls, IQ/IQC override and adjust-clock fields, loopback/update/sampling controls, termination-code outputs, RX status in/out registers, and RX analog CREG00-CREG11 plus override placeholders.
- Lane 1 fields visible at the end begin a new repeated lane instance: ASIC lane override input and TX override inputs 0-5, covering loopback, transceiver mode, TX clock/reset/invert/data/request/low-power/pstate/rate/width, wide-transfer, MPLLB select, detect-RX request, flyover, nyquist/disable/beacon/iboost/vboost, EQ cursors, DCC bypass/calculation, deskew, KR driver enable, TX clock deskew, VREG bypass, and DCC update fields.

## Control Flow

There is no runtime control flow in this header chunk. Runtime control flow is introduced only by C code that includes this header and passes the generated constants into register-access helper macros.

The typical use pattern is:

1. DCN 3.2.0 code includes `dcn_3_2_0_offset.h` for register addresses and this file for bit positions/masks.
2. Driver code builds register/shift/mask tables, often through token-pasting macro lists.
3. MMIO helper macros such as register read, write, set, update, and get helpers combine a field value with the matching `__SHIFT` and `_MASK`.
4. Hardware-visible state changes occur through the consuming helpers, not in this header.

Visible direct includers for this ASIC header include DCN32 resource, clock manager, IRQ service, GPIO factory/translation, and DMUB support files under `sources/linux/drivers/gpu/drm/amd/display/`. This chunk itself is PHY lane-oriented, so not every direct includer necessarily consumes these exact C20 PHY fields.

## State And Data Effects

- The header has no mutable state and performs no hardware access.
- The constants describe 16-bit register field layouts. Most masks are `0x0001L` through `0x8000L` single-bit fields or packed low/mid/high bit ranges such as `0x007FL`, `0x3F80L`, `0x0C00L`, and `0xFFFFL`.
- TX-related consumers can use the visible fields to control or observe TX analog clocks, reset, serialization, data enable, refgen, VCM hold, loopback, data rate, RX detect, vboost, EQ pre/post/main cursors, DCC bypass/update, deskew, KR drive, VREG bypass, and load-clock/self-clear behavior.
- RX-related consumers can use the visible fields to override or observe reset, polarity, data enable, request, low-power, pstate, rate/width, load values, signal detect, VCO, CDR, DPLL, CTLE/VGA/DFE/slicer adaptation, power sequencing, calibration status, statistic counters, IQ correction, DAC/VDAC controls, AFE routing, loopback, sample selection, and analog CREG test/trim controls.
- Repeated lane prefixes are part of the state model. Lane 0 dominates this chunk, while lane 1 begins at line 195180; consumers depend on the prefix to bind the same logical field layout to the correct PHY lane.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` is the paired address/header dependency. It supplies MMIO register offsets such as the C20 PHY CR4 lane addresses; this chunk supplies only bit positions and masks.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c` directly include this generated shift/mask header.
- Runtime access depends on AMD display register helper infrastructure, which expects matching register offsets, field shifts, and masks. The helpers are outside this chunk.
- Hardware semantics for valid field values, latch timing, self-clearing bits, calibration completion, and reserved-bit behavior are not encoded here; those dependencies live in consumers and hardware documentation.

## Risks And Invariants

- Numeric fidelity is the main invariant. Incorrect shift or mask values still compile but can program or read the wrong hardware bits.
- Shift/mask pairs must remain aligned. Packed fields such as cursor values, load values, VCO frequencies, pstate/rate/width fields, calibration trims, statistic counters, and DFE/slicer offsets are especially sensitive to one-bit drift.
- Macro names are API names. Token-pasting consumers depend on exact register prefixes, field names, and suffixes, so renaming a generated macro can break builds even if the numeric value is unchanged.
- Reserved masks must be preserved when generated. Consumers should avoid writing reserved fields unless hardware sequencing explicitly requires it.
- The lane prefix is semantically significant. Accidentally substituting `LANE0` for `LANE1`, or vice versa, can route a control to the wrong physical lane.
- Override-enable fields are paired with override-value fields throughout this range. Setting an override value without the corresponding enable bit, or corrupting the enable mask, can make diagnostics appear ineffective or can force unexpected PHY state.
- Many fields touch PHY power, clocks, reset, CDR/VCO calibration, DFE/adaptation, and equalization. Bad masks around these fields can cause link-training failures, missed calibration, incorrect receiver detection, unstable CDR lock, or disabled TX/RX data paths.
- This is a generated ASIC contract. Manual edits are brittle because nearby DCN/C20 PHY headers are similar but not necessarily layout-compatible.

## Unresolved Cross-Chunk References

- Lines before 192916 contain the comment block and `__SHIFT` definitions for `C20_PHY_CR4_LANE0_DIG_ANA_XF_TX_STAT_EQ_OVRD_0`; this chunk begins with only the tail masks for that register.
- Lines after 195303 contain the remaining masks for `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_5` plus later lane 1 TX override/ASIC in/out/misc groups and any subsequent C20 PHY lane definitions.
- Absolute register offsets, base indices, and lane address mapping are outside this chunk in `dcn_3_2_0_offset.h`.
- Valid enumerated values for fields such as pstate, rate, width, VCO load, DFE taps, CTLE/VGA settings, slicer controls, and calibration modes are not defined in this shift/mask slice.
- The exact runtime consumers for these specific C20 PHY lane fields are not identifiable from the macros alone; direct includers are visible, but field-level use may be generated through token-pasting lists or hidden behind MMIO helper abstractions outside this range.
