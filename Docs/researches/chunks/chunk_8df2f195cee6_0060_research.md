# Chunk Research: chunk_8df2f195cee6_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 144311-145870

## Scope

This chunk is the final slice of the generated DCN 4.1.0 shift/mask header. It contains `#define` constants for bit shifts and bit masks in `DPCSSYS_CR3_*` lane/debug registers, then ends the file with several empty `rdpcstx*_rdpcstxdebugind` address-block comments and the closing `#endif`.

The range is data-only C preprocessor content. It has no functions, structs, enums, inline helpers, or executable statements. The first visible lines are the tail of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`, whose register comment and earlier fields are just before this chunk. After that boundary, the chunk covers complete analog TX/RX lane fields, raw-lane PCS/PMA transfer fields, FSM status/control fields, IRQ status/clear/mask fields, TX/RX control fields, ATE override fields, and the final `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2` field group.

## APIs And Data Defined

- The public surface is a generated macro API. Each field has a `__SHIFT` macro and a matching `_MASK` macro named as `DPCSSYS_CR3_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR3_<REGISTER>__<FIELD>_MASK`.
- The chunk contains 1,389 visible `#define` lines. Most masks are 16-bit values with an `L` suffix, matching the 16-bit indexed PHY/debug register shape in this part of the file.
- Field groups use comment headers like `//DPCSSYS_CR3_LANEX_ANA_TX_OVRD_MEAS`; consumers do not compile these comments, but they mark register grouping for reviewers and generated-diff tools.
- Visible analog TX groups include measurement override, power override, alternate bus, ATB measurement, DCC DAC/control, termination code/control, clock override, TX misc controls, mux selection, VREG control, and reserved registers.
- Visible analog RX groups include RX clock controls, CDR/deserializer controls, slicer and power controls, squelch, calibration muxes, ATB/regref measurement, VDAC ranges, CDR VREG, and RX VREG control.
- Visible raw-lane PCS groups include TX/RX override inputs, PCS inputs/outputs, RX adaptation ACK/FOM, equalization data, lane number, ATE override input, termination controls, RX phase-2 calibration, and late TX/RX override additions.
- Visible FSM groups include override controls, memory/status monitors, fast calibration/adaptation flags, common calibration statuses, DCC flags/status, lock bits, OCLA enables, TX EQ update status, and RX IQ phase offset.
- Visible IRQ groups include individual RX/TX reset/request/rate/pstate/adapt/phase-cal/loopback/DCC interrupt status bits, matching clear bits, and mask registers.
- Visible PMA and TX/RX control groups include MPLL lane/supervisor overrides, TX/RX PMA override outputs, mPHY override inputs/outputs, RX adaptation override outputs, TX/RX FSM enables, clock/DCC status, loss-of-signal mask timing, data-enable override timing, and OCLA controls.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow only when included by AMD display code that token-pastes register and field names into MMIO helper operations.

The typical consuming flow is:

1. DCN 4.1.0 code includes `dcn_4_1_0_offset.h` and this matching `dcn_4_1_0_sh_mask.h`.
2. Register helper macros resolve an offset from the offset header and a field position from this header.
3. `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, or related helpers use the mask and shift to extract or update the selected field.
4. The resulting MMIO access programs or observes display PHY/lane state, IRQ state, firmware-visible DMUB state, clock state, or debug/control registers.

For this exact visible range, the likely control effects are indirect: enabling overrides, forcing TX/RX state, requesting resets, masking or clearing lane interrupts, selecting loopback/test paths, reading ACK/status fields, or changing calibration and adaptation behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define compile-time bit layout for hardware register fields. A consuming write can mutate PHY/lane hardware state, while a consuming read can decode hardware status.
- State represented by the field names includes TX/RX reset and request handshakes, power-state and low-power-disable values, data width/rate settings, MPLL selection/enables, TX beacon/async/data enables, RX adaptation controls, LOS thresholds, VCO/ref load values, equalization coefficients, termination controls, calibration flags, and IRQ mask/clear/status bits.
- Override pairs are common. Fields named `*_OVRD_VAL` or `*_REG` are usually paired with `*_OVRD_EN`, `OVRD_*`, or `*_OVRD_EN` fields; using only the value field without the enable field may have no hardware effect.
- Reserved and `NC*` fields are explicitly represented with masks. Consumers should preserve these bits unless hardware documentation says otherwise.

## Dependencies

- The matching offset definitions for this ASIC live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this file supplies field layout only, not register addresses.
- DCN 4.1.0 consumers include this header in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`.
- The generated register helpers depend on macro conventions such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, and token-pasted `reg__field_MASK` / `reg__field__SHIFT` names.
- Related DPCS register offsets are visible in the DPCS 4.2.0 offset header family for many `DPCSSYS_CR3_*` names, but this chunk itself is the DCN 4.1.0 sh/mask contract.
- Hardware semantics are external to this generated header. The exact legal values for multi-bit fields like `RATE`, `WIDTH`, `PSTATE`, `IBOOST_LVL`, EQ taps, VCO load values, and calibration muxes require the ASIC register specification or consuming driver logic.

## Risks And Invariants

- Exact generated values are the main invariant. A wrong shift or mask can silently update the wrong bitfield in a PHY/debug register.
- Shift and mask pairs must agree. For example a field shifted by `0x8` with mask `0x0F00L` implies a four-bit field at bits 11:8; changing only one side breaks all helper extraction/update code.
- Token-pasted names are part of the API. Renaming a register, field, `__SHIFT` suffix, or `_MASK` suffix can break compilation even when numeric values are unchanged.
- Many groups contain override-enable gates. Misprogramming these fields can force lane TX/RX, PLL, adaptation, loopback, or calibration behavior away from hardware/FSM control.
- IRQ clear and mask fields are single-bit and similarly named to status fields. Mixing status, clear, and mask register field macros can acknowledge or suppress interrupts unexpectedly.
- The chunk starts mid-register at `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`; chunk-local tooling must not treat the first visible macros as a complete group.
- The chunk closes the header with `#endif`. Concatenating or extracting this range alone is not a standalone valid replacement for the whole header.
- Reserved and `NC` masks are present and should not be assumed writable payload fields.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is before this chunk, including the comment header and earlier `__SHIFT` definitions.
- The include guard opening, license text, most earlier DCN 4.1.0 field definitions, and the register families preceding this CR3 lane/debug tail are outside this chunk.
- Actual register offsets for these field groups are outside this file's visible range and must be resolved from the matching generated offset headers and base-address macros.
- The driver code paths that decide when to program these lane, PMA, PCS, FSM, IRQ, and ATE fields are outside this chunk.
- The generated source database or ASIC specification that explains reserved bits, legal enumerations, and side effects is not present here.
