# Chunk Research: chunk_a176999b98e3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 14795-17318

## Scope

This chunk is a generated DCN 3.0.0 register shift/mask header slice. It contains preprocessor constants for AMD display pipeline register fields, not functions or data objects. The visible range starts in the DPP0 CNVC configuration block at `CNVC_CFG0_FCNV_FP_SCALE_G` and ends after the first `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT` definition, before that register's remaining field/mask constants.

The chunk contains 2,113 visible `#define` lines. They follow the generator naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values are bit positions and bit masks for display hardware registers. Most masks use an `L` suffix and are intended to be consumed through AMD display register helper macros rather than as standalone runtime APIs.

## APIs And Data Defined

The chunk contributes macro APIs for these visible address-block groups:

- Continuing DPP0 CNVC config fields before the first visible address-block marker: floating-point conversion scale for G/B, color keyer control/ranges, 2-bit alpha LUT, pre-dealpha, pre-CSC matrix A/B coefficient pairs, coefficient format, pre-degamma, and pre-realpha.
- `dce_dc_dpp0_dispdec_cnvc_cur_dispdec`: `CNVC_CUR0_CURSOR0_*` cursor enable/mode/color/floating-point scale-bias fields.
- `dce_dc_dpp0_dispdec_dscl_dispdec`: `DSCL0_*` scaler, coefficient RAM, tap control, 2-tap sharpening, scale ratios, filter initial values, black color, update pending, autocal, overscan, OTG blanking, RECOUT/MPC sizing, line-buffer format/partitioning, DSCL memory power, output-buffer control, and output-buffer memory power fields.
- `dce_dc_dpp0_dispdec_cm_dispdec`: `CM0_*` color management fields for bypass/control, post-CSC matrices, gamut remap matrices, biases, gamma correction LUTs, blend gamma LUTs, shaper LUTs, memory power controls/status, 3D LUT mode/index/data/read-write/output normalization/offsets, and test-debug access.
- `dce_dc_dpp0_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON12_*` performance counter control, counter state selection, perfmon control, interrupt/status/ack fields, and high/low counter value readout fields.
- `dce_dc_dpp1_dispdec_dpp_top_dispdec`: `DPP_TOP1_*` DPP clock/gating, soft reset, CRC value/control, and host-read rate fields.
- `dce_dc_dpp1_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG1_*` CNVC format, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC, coefficient format, pre-degamma, and pre-realpha fields.
- `dce_dc_dpp1_dispdec_cnvc_cur_dispdec`: `CNVC_CUR1_CURSOR0_*` cursor control/color/FP scale-bias fields.
- `dce_dc_dpp1_dispdec_dscl_dispdec`: first part of `DSCL1_*` scaler fields through `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT`.

These macros form a compile-time ABI between generated register descriptions and the display driver register access layers. They do not allocate storage, declare symbols, or provide callable APIs.

## Control Flow

There is no executable control flow in this range. Runtime behavior enters indirectly when display driver code includes this header and expands register-field lists.

Typical consumers use macros such as `TF_SF`, `TF2_SF`, `IPP_SF`, and related register-list definitions to bind a register field to its generated shift and mask. Those field descriptors are then used by lower-level register helpers such as register set/get/update paths to pack field values into MMIO writes or extract fields from MMIO reads.

The hardware behaviors represented by this chunk include:

- CNVC format conversion, color keying, alpha handling, pre-CSC/pre-degamma/pre-realpha programming.
- Cursor enable/mode/color programming for DPP0 and DPP1 cursor paths.
- DSCL coefficient RAM programming, scaling mode/taps/ratios/initial phases, line-buffer setup, overscan/blanking geometry, and memory power controls.
- CM post-CSC, gamut remap, gamma/blend gamma/shaper LUT programming, 3D LUT host access, and color-management power state control.
- DPP clock gating, resets, CRC capture, and performance counter configuration/readback.

The chunk also defines status/current/pending fields, for example `*_CURRENT`, `*_UPDATE_PENDING`, memory power state fields, perf counter active/status/ack fields, and CRC one-shot pending bits. The polling or acknowledgement loops that use those fields are outside this slice.

## State And Data Effects

The macros themselves have no state and cause no side effects. They affect state only when driver code uses them to construct MMIO register accesses.

Important represented hardware state includes:

- Display data formatting state: pixel format, alpha-plane enablement, expansion/conversion/bypass mode, crossbar channel selection, clamping, and FP bias/scale.
- Color pipeline state: pre-CSC/post-CSC/gamut-remap coefficients, degamma/gamma/blend/shaper LUT modes and LUT contents, 3D LUT index/data and output normalization/offset programming.
- Geometry and scaler state: tap counts, scale ratios, filter phases, overscan, OTG blanking, RECOUT/MPC dimensions, line-buffer memory format and partitions.
- Power and clock state: DPP clock enable/gating, CNVC/DSCL/CM/OBUF soft reset bits, DSCL/CM/OBUF memory power force/disable/state fields.
- Observation/debug state: CRC values/control, performance counter configuration, counter value readback, interrupt status/ack fields, and CM test-debug index/data.

Because many fields are paired `_SHIFT`/`_MASK` definitions, the state invariant is that each field's shift must match the least significant bit of its mask. Generated consumers assume this relationship and generally do not validate it at runtime.

## Dependencies

- Register offsets and base indices for the same hardware blocks are defined in sibling generated offset headers, especially `dcn_3_0_0_offset.h`; this chunk supplies only field positions and masks.
- This header is included by DCN 3.0 display code paths such as DMUB, IRQ, GPIO, and display pipeline setup code.
- DPP/scaler/color-management consumers are organized through display register lists, including patterns visible in `display/dc/dpp/dcn10/dcn10_dpp.h`, where `TF_SF(REGISTER, FIELD, mask_sh)` entries require the corresponding `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros from generated headers.
- CNVC/IPP consumers similarly use field-list macros such as `IPP_SF(...)`.
- The generated names are also coordinated with ASIC-generation variants in other `dcn_*_sh_mask.h` files; some fields are stable across generations, while others differ.

## Risks And Invariants

- The chunk boundaries are not semantically complete. It starts after `CNVC_CFG0_FCNV_FP_SCALE_R` and after earlier `CNVC_CFG0_FORMAT_CONTROL`/FP bias definitions. It ends in the middle of `DSCL1_LB_V_COUNTER`; the `V_COUNTER_C` shift and both masks are on following lines outside this chunk.
- Manual edits are high risk because these constants are generated hardware ABI. A single wrong bit position or mask can cause incorrect MMIO programming, corrupt display color/scaling state, break cursor composition, misread status bits, or hang polling on pending/current/status fields.
- Field names containing `MASK` generate macro names such as `CM0_CM_SHAPER_LUT_WRITE_EN_MASK__CM_SHAPER_LUT_WRITE_EN_MASK_MASK`, `CM0_CM_3DLUT_READ_WRITE_CONTROL__CM_3DLUT_WRITE_EN_MASK_MASK`, and `DC_PERFMON12_PERFCOUNTER_CNTL__PERFCOUNTER_OFF_MASK_MASK`. These are legitimate generated names but are easy to misread or accidentally normalize during refactors.
- DPP instance numbering matters. This range mixes DPP0 blocks and DPP1 blocks; register-list code must pair these masks with matching offset/register definitions or with instance-aware macros that intentionally reuse DPP0 field layouts.
- Some masks cover multi-bit signed or fixed-point coefficient fields, but the header does not encode signedness, scaling, coefficient format, or valid enumerations. Those constraints live in hardware specs or higher-level driver code.
- Status and ack fields share the same macro style as writable configuration fields. Higher-level code must know which fields are read-only, write-one-to-clear, pending/current mirrors, or normal writable controls.
- Several fields are duplicated across RAM A/RAM B and RGB channels. Copy/paste or generator drift across these repeated definitions would be hard to detect at compile time because all macros are numeric constants.

## Unresolved Cross-Chunk References

- The beginning of the DPP0 CNVC config block, including surface pixel format, format control, FP bias, and FP scale R, is before this chunk.
- The rest of `DSCL1_LB_V_COUNTER` and subsequent DPP1 DSCL memory power/output-buffer definitions are after this chunk.
- The matching register address definitions and base indices are in offset headers outside this chunk.
- The display register-list declarations that select which of these fields are used for DCN 3.0 initialization and programming are outside this slice.
- The higher-level semantics for enum values, coefficient formats, LUT programming sequences, power-state polling, CRC capture, perf counter event selection, and write-one-to-clear status/ack handling are not encoded here.
