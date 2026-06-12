# Chunk Research: chunk_eb6a65f90d9e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 15098-17607

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-group comments; there are no functions, structs, enums, storage definitions, includes, conditional compilation blocks, or runtime statements in the visible range.

The range contains 2,115 `#define` lines: 1,056 `__SHIFT` macros and 1,059 `_MASK` macros. The imbalance is from chunk boundaries. The first visible line is a trailing mask inside `CM1_CM_BLNDGAM_RAMA_REGION_8_9`, whose comment, four shifts, and first mask are before this chunk. The final visible line is a trailing mask inside `CM2_CM_BLNDGAM_RAMB_REGION_26_27`, whose final `REGION27_NUM_SEGMENTS_MASK` is after this chunk.

Major visible sections:

- Tail of DPP1 color-management blend-gamma RAM A region metadata, from the last masks for `CM1_CM_BLNDGAM_RAMA_REGION_8_9` through region pair `32_33`.
- DPP1 blend-gamma RAM B start/slope/base/end/offset and region-pair metadata.
- DPP1 color-management tail: HDR multiplier, CM memory power control/status, dealpha, coefficient format, shaper LUT and RAM A/B metadata, 3D LUT access/output normalization/output offsets, and CM test/debug index/data.
- DPP1 top-level and perfmon metadata: `DPP_TOP1_*` controls, CRC, soft reset, host-read control, and `DC_PERFMON12_*` counters/status/control fields.
- DPP2 front-end metadata: `CNVC_CFG2_*`, `CNVC_CUR2_*`, and `DSCL2_*` scaler, line-buffer, memory-power, and output-buffer fields.
- Start and most of DPP2 color-management metadata: `CM2_CM_CONTROL`, post-CSC, gamut remap, bias, gamma-correction RAM A/B, blend-gamma control/LUT/RAM A, and blend-gamma RAM B through partial region pair `26_27`.

## APIs And Data Surface

The exported API surface is macro-only. Each hardware register field is represented by generated constants using the naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing/extracting the field.
- `<REGISTER>__<FIELD>_MASK`: mask for the field in the 32-bit register value.

These macros are intended to pair with matching register offset macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`. Representative companion entries exist for visible registers such as `regCM1_CM_BLNDGAM_RAMA_REGION_8_9`, `regCM1_CM_SHAPER_CONTROL`, `regDC_PERFMON12_PERFCOUNTER_CNTL`, `regCNVC_CFG2_FORMAT_CONTROL`, and `regCM2_CM_BLNDGAM_RAMB_REGION_26_27`, each with a `_BASE_IDX` value.

Important visible macro families:

- `CM1_CM_BLNDGAM_*`: DPP1 blend gamma programming for RAM A and RAM B. RAM A begins partially at region pair `8_9`, continues through `32_33`, and RAM B covers start controls, per-channel slopes/base/end/offsets, and all region pairs `0_1` through `32_33`.
- `CM1_CM_SHAPER_*`: DPP1 shaper controls, offsets/scales, LUT index/data/write-enable fields, RAM A and RAM B start/end controls, and region pairs `0_1` through `32_33`.
- `CM1_CM_3DLUT_*`: DPP1 3D LUT mode, index, data, 30-bit data, read/write control, output normalization factor, and per-channel output offsets.
- `DPP_TOP1_*`: DPP1 top controls for clock gating, enable/output mode, soft reset, CRC values/control, command gating, and host read control.
- `DC_PERFMON12_*`: DPP1 performance counter and perfmon controls, state selectors, interrupt/status/ack fields, and counter-value fields.
- `CNVC_CFG2_*`: DPP2 conversion/configuration fields for surface pixel format, format control, FP conversion bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices for A/B banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR2_*`: DPP2 cursor controls, colors, and FP scale/bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaling mode/tap controls, manual replication, horizontal/vertical filter ratios/init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer data/memory/v-counter, DSCL memory power status/control, and OBUF controls.
- `CM2_CM_*`: DPP2 color-management controls, post-CSC A/B matrices, gamut-remap A/B matrices, bias, gamma-correction LUT and RAM A/B metadata, blend-gamma control/LUT/RAM A, and blend-gamma RAM B up to the partial `26_27` region pair.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the open `CM1_CM_BLNDGAM_RAMA_REGION_8_9` mask group.
2. Complete the rest of DPP1 blend-gamma RAM A and RAM B field metadata.
3. Define the DPP1 CM tail, including shaper, 3D LUT, memory-power, dealpha, coefficient-format, and debug fields.
4. Move into DPP1 top and perfmon blocks.
5. Enter DPP2 converter/cursor/scaler blocks.
6. Enter DPP2 color management and continue through blend-gamma RAM B region metadata until the chunk ends inside `CM2_CM_BLNDGAM_RAMB_REGION_26_27`.

Runtime sequencing is external. Driver code decides when to set update locks, program LUT indices/data, power memories, poll status, reset DPP blocks, configure scalers, collect CRC/perfmon counters, or write matrix coefficients. This header only supplies the field positions and masks used by those operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, acquire locks, or register callbacks.

The constants describe hardware state surfaces that consumers can later program or observe:

- DPP1 and DPP2 color pipeline state: blend/gamma/shaper RAM segment layout, LUT addressing, RAM-bank selection, matrix coefficients, bias fields, dealpha, coefficient formats, HDR multiplier, 3D LUT modes, and output normalization/offsets.
- DPP2 image conversion and cursor state: pixel format, alpha handling, floating-point conversion bias/scale, color keyer values, pre-CSC matrices, pre-degamma/realpha/dealpha, cursor enable/mode/size/pitch/color, and cursor FP scale/bias.
- DPP2 scaler and line-buffer state: coefficient RAM tap selection/data, scaler mode, tap counts, ratios, initial phases, black color, update/autocal flags, overscan, timing blanking, output sizes, line-buffer memory control/status, and OBUF behavior.
- DPP1 top/perfmon state: top-level DPP enable/gating/reset/CRC/host-read fields and performance counter run modes, event selectors, counted values, interrupt status/acknowledge bits, and counter values.

Visible layout invariants:

- Shift definitions normally precede masks within a register group, except where the chunk starts or ends inside a group.
- Two halfword fields commonly use shift `0x0` with mask `0x0000FFFFL` and shift `0x10` with mask `0xFFFF0000L`.
- Region-pair metadata for gamma/blend/shaper RAMs uses a repeated layout: region N LUT offset at shift `0x0`, region N segment count at shift `0xc`, region N+1 LUT offset at shift `0x10`, and region N+1 segment count at shift `0x1c`; masks are `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Instance suffixes identify hardware pipe/block instances. `CM1`, `DPP_TOP1`, and `DC_PERFMON12` belong to DPP1-related surfaces; `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` belong to DPP2-related surfaces.

## Dependencies

Direct syntactic dependency is only the C preprocessor. The semantic dependencies are broader:

- File-level context outside this range supplies the license, include guard, and complete generated register namespace for DCN 3.1.5.
- `dcn_3_1_5_offset.h` supplies the matching `reg...` addresses and `_BASE_IDX` values consumed with these shift/mask macros.
- AMD display register helper macros and tables depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling for token-pasted field access.
- Visible repository include sites for this DCN 3.1.5 header pair include `dmub_dcn315.c`, `irq_service_dcn315.c`, `dcn315_resource.c`, `hw_factory_dcn315.c`, and `hw_translate_dcn315.c`.
- Hardware-generated register metadata defines legal enum values, reserved bits, side-effect behavior, and write-one-to-clear semantics; this chunk exposes bit positions but not those higher-level rules.

There are no local `#include` directives or type dependencies in this line range.

## Risks And Edge Cases

- A wrong shift or mask can compile cleanly while programming the wrong hardware bits. In this chunk that can affect color conversion, gamma/shaper/blend LUTs, 3D LUT access, scaler setup, cursor format, memory power, CRC, and perfmon interrupt behavior.
- Repeated RAM region-pair definitions are dense and highly symmetric across DPP instance, RAM bank, channel, and region number. Generation or copy errors may only corrupt one bank, one color channel, or one region pair.
- Read-modify-write helpers rely on non-overlapping masks. Incorrect masks in packed matrix, LUT-region, scaler, perfmon, or control registers can clear neighboring fields.
- Boundary groups are incomplete in this isolated chunk: `CM1_CM_BLNDGAM_RAMA_REGION_8_9` lacks its comment, all shifts, and first mask, while `CM2_CM_BLNDGAM_RAMB_REGION_26_27` lacks its final segment-count mask. Parsers requiring complete shift/mask sets must merge adjacent chunks.
- Indexed LUT registers are order-sensitive in runtime code. These macros define index, data, control, write-enable, RAM-select, and read/write fields, but not the safe programming sequence.
- Memory power fields are split across CM, DSCL, line-buffer, shaper, 3D LUT, and OBUF surfaces. Treating status bits as controls, or failing to poll status after control writes, is a driver-level risk not encoded here.
- Perfmon interrupt status and acknowledge fields coexist with counter control fields. Consumer code must distinguish status, ack, and configuration masks to avoid losing or sticking interrupts.
- The same conceptual blocks appear across DCN revisions and DPP instances. Names from sibling headers or neighboring chunks are similar but not interchangeable with this DCN 3.1.5 register contract.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `CM1_CM_BLNDGAM_RAMA_REGION_8_9`, including the register comment, all four `__SHIFT` macros, and `CM_BLNDGAM_RAMA_EXP_REGION8_LUT_OFFSET_MASK`.
- Previous chunks: contain earlier DPP1 color-management fields, including CM controls, post-CSC/gamut-remap/bias/gamma-correction blocks, and blend-gamma RAM A regions before `8_9`.
- Next chunk: contains `CM2_CM_BLNDGAM_RAMB_REGION_26_27__CM_BLNDGAM_RAMB_EXP_REGION27_NUM_SEGMENTS_MASK` and later `CM2_CM_BLNDGAM_RAMB_REGION_28_29` through the rest of the DPP2 color-management tail.
- Later chunks are needed for remaining `CM2` shaper, HDR/memory power, 3D LUT, test/debug, and following DPP instances if present.
- Companion offset context is outside this chunk; line-local shift/mask macros must be resolved with `dcn_3_1_5_offset.h` for actual MMIO addresses.
- Runtime programming order, lock/update sequencing, polling rules, legal field values, and side-effect semantics are not available in this macro-only range and must be resolved from AMD display code or hardware documentation.
