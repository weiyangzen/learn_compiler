# Chunk Research: chunk_6c4a4d5d0543_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 14833-17363

## Scope

This chunk is a generated-style register shift/mask segment for AMD DCN 2.1 display hardware. It contains only C preprocessor `#define` constants for register bit fields; there are no functions, structs, enums, storage definitions, executable statements, includes, or conditional preprocessor branches in this range.

The range contains 2,116 `#define` lines: 1,059 `__SHIFT` macros and 1,057 `_MASK` macros. The imbalance is caused by chunk boundaries: line 14833 is the final mask for a `DSCL1_SCL_HORZ_FILTER_INIT` register group that starts in the previous chunk, while line 17363 stops inside the shift half of `CM2_CM_BLNDGAM_RAMA_REGION_8_9`.

Major visible sections:

- Tail of the `DSCL1` scaler block, from horizontal filter init through chroma/vertical filter ratios, black offset, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/v-counter, DSCL memory power, and OBUF controls.
- Full `dce_dc_dpp1_dispdec_cm_dispdec` field metadata for `CM1`, covering color-management control, input CSC, gamut remap, bias, degamma, blend gamma, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT, 3D LUT, and test/debug registers.
- Full `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` field metadata for `DC_PERFMON12`, including perfcounter control/state, perfmon control, counter interrupt/status/ack, and counter value registers.
- Start of DPP instance 2: `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, and a complete `DSCL2` scaler block.
- Start of `dce_dc_dpp2_dispdec_cm_dispdec` field metadata for `CM2`, from color-management control through degamma RAM A/B and into blend-gamma RAM A region definitions.

## APIs And Data Surface

The exported API is macro-only. Each register field is represented by paired constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`: mask for the field within the 32-bit register value.

These names are intended to pair with matching register address macros from `dcn_2_1_0_offset.h` and to be consumed by AMD display register helper macros that token-paste register and field identifiers, such as `FD(reg__field)`, `REG_SET`, `REG_UPDATE`, and related SOC15 register access wrappers.

Important field groups in this chunk:

- `DSCL1` and `DSCL2`: scaler coefficient RAM selection/data, mode/tap counts, 2-tap/sharpness controls, manual replication, horizontal and vertical scale ratios, initial phases, chroma and bottom-field variants, black offset, update pending, autocal, external overscan, OTG blank timing, recout/MPC sizing, line-buffer memory configuration/status, DSCL memory power controls/status, and output-buffer behavior.
- `CM1` and partial `CM2`: color pipeline controls, input CSC matrices, gamut remap matrices, luma/chroma/RGB bias, degamma LUT index/data/write controls, RAM A/B piecewise region start/slope/end/segment metadata, blend-gamma LUT and RAM A/B metadata, shaper LUT and RAM A/B metadata, 3D LUT mode/index/data/read-write/output normalization/offsets, coefficient format, HDR multiplier, dealpha, memory power, and debug access fields.
- `DC_PERFMON12`: performance counter event selection, counted value selection, increment/run/interrupt modes, per-counter state selectors, perfmon report/count-off controls, interrupt status/ack fields, and low/high counter-value fields.
- `DPP_TOP2`: DPP clock gating, enablement, output mode, command gating, CRC controls/values, soft reset, and host-read control fields.
- `CNVC_CFG2`: pixel format, alpha enable/multiplication, format expansion and floating-point conversion bias/scale fields, color-keyer controls, key colors, and alpha 2-bit LUT entries.
- `CNVC_CUR2`: cursor enable/mode/2x magnification/pitch/line-per-chunk/size fields, cursor color entries, and cursor FP scale/bias fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order: finish the open `DSCL1` group, define the full `CM1` block, define `DC_PERFMON12`, then progress through DPP2 top/CNVC/cursor/scaler and into `CM2`.

Runtime sequencing is external. Consumer code decides when to lock updates, program scaler coefficients, write color LUTs, poll status bits, acknowledge perfmon interrupts, reset blocks, or power memories. This header only supplies the bit encodings used by those operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, take locks, register callbacks, or mutate driver structures.

The constants describe hardware state surfaces that consumers can later affect:

- Scaler and line-buffer state for DPP pipes 1 and 2, including scale ratios, initial phases, output sizes, overscan, memory partitioning, and output buffering.
- Color pipeline state for pipe 1 and the beginning of pipe 2, including CSC/gamut matrices, degamma/blend/shaper LUT programming, 3D LUT access, HDR multiplier, coefficient format, and memory power controls.
- Performance-monitor state for the DPP1 perfmon instance, including counter run modes, event selectors, interrupt status/acknowledge bits, and counter values.
- DPP2 top-level state such as reset, clock gating, CRC collection, host read routing, converter configuration, cursor configuration, and DSCL power/status.

Important invariants visible in the generated layout:

- Shift definitions normally precede mask definitions for each register.
- Packed two-field registers commonly use low/high halfword placement: shift `0x0` with mask `0x0000FFFFL`, and shift `0x10` with mask `0xFFFF0000L`.
- Region-pair LUT metadata uses a repeated pattern: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`.
- Instance suffixes encode hardware pipe identity. `CM1`/`DSCL1` describe DPP pipe 1, while `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` describe pipe 2 surfaces.

## Dependencies

Direct syntactic dependency is only the C preprocessor. Semantic dependencies include:

- The file-level license, include guard, and earlier/later register definitions in `dcn_2_1_0_sh_mask.h`, outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, which provides matching MMIO register offset and base-index macros.
- AMD display register helpers that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling for token-pasted field access.
- Hardware-generated register metadata for DCN 2.1; this chunk alone cannot prove legal enum values, write-one-to-clear behavior, or reserved-bit requirements.

Observed repository consumers of `dcn_2_1_0_sh_mask.h` and its matching offset header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`

## Risks And Edge Cases

- Wrong shifts or masks can silently program the wrong hardware bits. In this chunk that can affect scaler setup, color conversion, gamma/LUT contents, cursor format, DPP resets, memory power, CRC collection, and performance-monitor interrupts.
- Read-modify-write helpers depend on masks that do not overlap neighboring fields. A single incorrect mask in packed matrix, LUT-region, or control registers could clear unrelated fields.
- LUT and RAM region programming is highly repetitive across colors, RAM A/B banks, and region pairs. Copy/generation errors can compile cleanly while corrupting only one channel, one RAM bank, or one segment range.
- `CM*_LUT_WRITE_EN_MASK` and `CM*_3DLUT_READ_WRITE_CONTROL` fields gate indexed LUT writes. Incorrect write-enable or RAM-select masks could write the wrong color component or bank.
- Memory power control/status fields are split across CM, DSCL, line-buffer, shaper, HDR 3D LUT, and OBUF memories. Misprogramming them can cause hangs or readback failures rather than obvious compile-time errors.
- Perfmon interrupt fields pair status and acknowledge bits. Treating ack/status masks as ordinary writable fields can lose interrupts or leave them stuck asserted.
- Instance-number symmetry is important. `DSCL1` and `DSCL2`, plus `CM1` and `CM2`, are similar but not fully co-located in this chunk; consumers often rely on generated tables that must match the same instance numbering in the offset header.
- The chunk is not aligned to register groups, so tools that require complete shift/mask pairs must merge boundary context with neighboring chunks.

## Unresolved Cross-Chunk References

- The chunk starts at `DSCL1_SCL_HORZ_FILTER_INIT__SCL_H_INIT_INT_MASK`; the register comment and both shift definitions, plus the fractional mask, are in the previous chunk.
- Earlier `DSCL1` definitions, including coefficient RAM, mode/tap control, DSCL control, 2-tap control, manual replication, and the start of horizontal filter setup, are before this range.
- The chunk ends after `CM2_CM_BLNDGAM_RAMA_REGION_8_9__CM_BLNDGAM_RAMA_EXP_REGION9_LUT_OFFSET__SHIFT`; the matching region-9 segment shift and all masks for `CM2_CM_BLNDGAM_RAMA_REGION_8_9` are in the next chunk.
- Later `CM2` blend-gamma RAM A region pairs, RAM B definitions, shaper, 3D LUT, memory power, and debug fields are outside this range.
- Matching `mm...` register offsets and `_BASE_IDX` values are not present here; they must be resolved from `dcn_2_1_0_offset.h`.
- Runtime programming order, locking, polling, valid enum values, and side-effect semantics are not encoded in this macro-only chunk and must be resolved from DCN 2.1 display code or hardware documentation.
