# Chunk Research: chunk_ef52dfb35ce0_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 66350-68742

## Scope Notes

This chunk is a generated register shift/mask slice from the DCN 3.2.0 ASIC register header. It contains C20 PHY CR0 lane register field constants, beginning in the middle of `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1` mask definitions and ending in the middle of `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN`.

The visible range has 224 register-comment blocks and 2,169 `#define` lines: 1,083 `__SHIFT` constants and 1,086 `_MASK` constants. It has no executable C, function bodies, structs, enums, include directives, or conditional preprocessor logic.

## APIs And Register Field Constants

The exported API surface is the macro namespace for C20 PHY CR0 lane 2 RX and lane 3 TX bitfields. Consumers use the generated names in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` to encode, update, and decode hardware register fields.

Visible lane 2 RX macro families include:

- Tail of `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`, with masks for DFE tap 1, AFE rate, AFE bias, and AFE VCM adjustment; the matching shift definitions are before this chunk.
- `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_2`, `ASIC_OUT_0`, `OVRD_MISC`, and `OVRD_EQ_IN_5` through `OVRD_EQ_IN_11`, covering RX equalizer IQ, AFE bias/CTLE fields, ASIC handshake status, and override-enable pairs for DFE tap offset and EQ/AFE controls.
- `C20_PHY_CR0_LANE2_DIG_RX_PWRCTL_*`, including P-state programming for `P0`, `P0S`, `P1`, and `P2`, power-up timers, RX control, and RX status fields.
- `C20_PHY_CR0_LANE2_DIG_RX_VCOCAL_*`, covering VCO calibration control, timing, and status fields.
- `C20_PHY_CR0_LANE2_DIG_RX_LBERT_*`, CDR control/status, DPLL frequency/bounds, and a large `RX_ADPTCTL_*` group for adaptation configuration, reset, status, DFE tap status, slicer controls, DCC offsets, fast flags, and SSM configuration/final-code fields.
- `C20_PHY_CR0_LANE2_DIG_RX_STAT_*`, including match controls, statistic controls, sample counts, statistic counters, calibration-comparator clock control, statistic stop, and extended load values.
- `C20_PHY_CR0_LANE2_DIG_RX_IQC_CTL_*`, covering IQ calibration reset adjustment, configuration, and status.
- `C20_PHY_CR0_LANE2_DIG_ANA_XF_RX_*`, covering analog crossbar/control overrides, power overrides, signal-detect calibration, VCO overrides, calibration controls, VDAC/DAC controls, AFE overrides, scope/slicer/ANA IQ controls, IQC bypass/data adjustment, loopback, AFE update, sample selection, termination-code override/clocking, status outputs/inputs, and `ANA_CREG00` through `ANA_CREG11` plus `CREG0/CREG1` override fields.

Visible lane 3 TX macro families include:

- `C20_PHY_CR0_LANE3_DIG_ASIC_LANE_OVRD_IN`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_*`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_*`, covering lane-level and TX ASIC inputs/outputs, override values, and override enable bits.
- `C20_PHY_CR0_LANE3_DIG_TX_PWRCTL_*`, including TX P-state programming for `P0`, `P0S`, `P1`, and `P2`, power-up timers, TX control, and TX status.
- `C20_PHY_CR0_LANE3_DIG_TX_DCC_CTL_*`, TX statistic controls, TX clock-align controls/status, TX LBERT control and pattern registers, TX level-calculation status, and TX FIFO control.
- `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_*`, covering TX analog override outputs for clocks, reset, serialization/data enable, refgen, VCM hold, regulator/bleeder controls, data rate, loopback clock, RX-detect, ref select, VBOOST, word clock, async reset, termination-code override/clocking, and analog DCC enable/config/calibration override fields.

## Control Flow

There is no runtime control flow in this chunk. The file is a preprocessor constant table. At compile time, including translation units receive the macro definitions, and all behavior is driven by external register-access code that selects an address or indirect register and uses these field shifts and masks.

The effective usage pattern is:

1. External code identifies the relevant C20 PHY lane register through generated offset/address metadata or a register table.
2. It reads or composes a register value.
3. It uses this chunk's `__SHIFT` constants to align field values and `_MASK` constants to isolate or clear fields.
4. It writes the final value back through AMDGPU/display register helpers.

## State And Data Model

The represented state is hardware register state, not C memory owned by this header. Each macro describes a bit position or bit mask inside a C20 PHY CR0 lane 2 RX or lane 3 TX register.

State categories visible in this chunk include:

- Power sequencing state: RX and TX P-states, analog/digital clock enables, reset bits, VCO calibration reset/continuous-calibration enables, TX RX-detect/VBOOST allowance, and power-up timing fields.
- Link/PHY adaptation state: RX equalizer, DFE tap offsets/status, CTLE/VGA/ATT adaptation, slicer controls, DCC offsets, IQ calibration, CDR, DPLL, VCO calibration, and SSM fields.
- Test and measurement state: LBERT modes/patterns/errors, statistic match/control/sample/counter fields, calibration-comparator clock controls, and TX clock-align status.
- Analog override state: many fields pair a value bit or packed value with an `OVRD_EN`/override-enable bit. These expose manual control over analog clocks, reset, data enable, serial enable, refgen, VCM, regulators, termination, DCC, loopback, AFE, and calibration signals.
- Status state: `ACK`, `VALID`, adaptation status, RX/TX status outputs, VCO calibration status, CDR/DCC/statistic status, and `ANA_XF_*_STAT_*` register fields.

Most masks are 16-bit values because these C20 PHY register fields are packed into 16-bit-style register words. Some packed fields consume the full word with `0xFFFFL`, while reserved regions are explicitly represented by `RESERVED_*` shift/mask pairs.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_2_0_sh_mask.h` for the license block, include guard, earlier DCN/display register definitions, and adjacent C20 PHY register groups. The include guard `_dcn_3_2_0_SH_MASK_HEADER` is opened near the top of the file, outside this range.

Direct consumers of this header include DCN 3.2 AMDGPU/display implementation files that include both `dcn/dcn_3_2_0_offset.h` and `dcn/dcn_3_2_0_sh_mask.h`, such as:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`

Exact C20 PHY macro names from this chunk also appear in the generated DPCS 4.2.3 shift/mask header, for example `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`. A targeted search outside generated `*_sh_mask.h` files did not find direct textual users of the exact sample macro names checked from this range. They may be consumed indirectly through generated register tables/macros, retained for hardware coverage, or unused in this source snapshot.

## Risks And Edge Cases

- The requested range starts at line 66350 in the middle of `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`. The four mask constants are visible, but the register comment and shift definitions are immediately before the chunk.
- The requested range ends at line 68742 in the middle of `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN`. The `VAL__SHIFT`, `RESERVED_15_1__SHIFT`, and `VAL_MASK` definitions are visible, but `RESERVED_15_1_MASK` is immediately after the chunk.
- These constants describe hardware programming fields. A single incorrect shift or mask can silently program the wrong analog/PHY control bit, especially in repeated lane/P-state/override blocks where names differ only by lane, state, or suffix.
- Override fields are risky because many registers include adjacent value and override-enable bits. Setting a value field without its enable bit may do nothing, while setting the enable bit with an unintended value can force analog PHY behavior.
- Reserved masks are present throughout the range. Consumer code should avoid treating `RESERVED_*` fields as ordinary writable feature bits unless directed by hardware documentation.
- The `L` suffix on masks such as `0x8000L` and `0xFFFFL` should be handled through unsigned-safe register helper paths. Although most visible masks are 16-bit, type promotion mistakes can still matter in generic bitfield code.
- RX lane 2 and TX lane 3 definitions are adjacent in this chunk but are not interchangeable. The shared C20 PHY naming pattern can make cross-lane copy/paste mistakes hard to spot.

## Unresolved Cross-Chunk References

- The start of `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`, including the register comment and all `__SHIFT` definitions for its visible masks, is before line 66350.
- Earlier lane 2 RX ASIC input and EQ register groups, including `ASIC_RX_ASIC_IN_*`, `ASIC_RX_CDR_VCO_ASIC_IN`, and earlier `OVRD_EQ_IN_*` blocks, are before this chunk.
- The continuation of `C20_PHY_CR0_LANE3_DIG_ANA_XF_TX_ANA_DCC_CAL_COMP_EN`, specifically `RESERVED_15_1_MASK`, is after line 68742.
- Additional lane 3 TX analog DCC calibration control/data and status/override blocks continue after this chunk.
- The complete lane 3 RX definitions and lane 3 TX definitions before `ASIC_LANE_OVRD_IN` are outside this range; this chunk only covers the beginning of lane 3 TX after the lane 2 RX section ends.
- Register address/offset metadata, generated register-access tables, and semantic hardware documentation are outside this shift/mask chunk.
