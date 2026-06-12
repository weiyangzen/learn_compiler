# Chunk Research: chunk_02c4b75e91df_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 15008-17522

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains only preprocessor constants, grouped by register comments and `addressBlock` comments. There are no functions, structs, enums, conditionals, or runtime statements in this range. The macros encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for Display Pipe Processor and color-management registers for DPP instances 1, 2, and the beginning of DPP instance 3.

The chunk starts mid-register at `CM1_CM_DGAM_RAMB_START_CNTL_R` with mask macros whose matching shift macros are in an earlier chunk. It ends mid-register at `DSCL3_SCL_BLACK_OFFSET` after two shift macros, with the corresponding masks in the next chunk.

## APIs And Exports

The exported surface is a set of C preprocessor symbols intended for register access helpers elsewhere in the AMDGPU DC code. Naming follows:

- `<REGISTER>__<FIELD>__SHIFT` for a field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk covers these major groups:

- `CM1_*` color-management macros, continuing DPP1 color-management output/gamma state. This includes degamma RAM B region/end/slope macros, regamma control/LUT/RAM A/RAM B region macros, HDR multiplier, range clamp, denorm, CMOUT, random seed, and CM memory power control/status fields.
- `DC_PERFMON13_*` performance monitor counter, threshold, state, interrupt/status/ack, and read-value macros for DPP1 perf monitor instance 13.
- `DPP_TOP2_*`, `CNVC_CFG2_*`, `CNVC_CUR2_*`, `DSCL2_*`, and `CM2_*` macros for DPP2 top control, converter config, cursor color controls, scaler/line-buffer/output-buffer controls, and color-management blocks.
- `DC_PERFMON14_*` macros for DPP2 perf monitor instance 14.
- `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, and the beginning of `DSCL3_*` macros for DPP3.

Representative register families and exported fields include:

- DPP top: clock enable/gating, rate control, soft reset, CRC value/control, and host read rate.
- CNVC config: surface pixel format, format expansion/conversion, alpha, bypass, floating-point scale/bias, denormalization, and color-keyer low/high thresholds.
- CNVC cursor: cursor enable, expansion/inversion/mode, update pending, min/max, colors, and cursor FP scale/bias.
- DSCL scaler: coefficient RAM select/data, scaler mode, tap control, boundary/two-tap behavior, manual replication, horizontal/vertical scale ratios and initial phases, overscan, OTG blanking, recout/MPC sizes, line-buffer format and partitioning, memory power control/status, and OBUF control.
- CM color pipeline: matrix coefficients, input gamma LUT read/write/autofill, input/output CSC, gamut remap, bias/scale values, degamma/regamma LUT controls and RAM region maps, HDR multiplier, range clamps, denorm, CMOUT controls, random seeds, and memory power control/status.
- DC perfmon: counter selector, enable/clear/control fields, threshold and interrupt mode fields, test debug index, counter state for eight counters, high/low compare values, status/ack bits, and high/low readback fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

- Macros are grouped under comments naming registers.
- Register groups are grouped under `addressBlock` comments.
- For each register, shift macros usually precede mask macros.
- Repeated hardware instances use the same field layout with instance-numbered prefixes such as `CM1`, `CM2`, `DPP_TOP2`, `DPP_TOP3`, `DSCL2`, `DSCL3`, `DC_PERFMON13`, and `DC_PERFMON14`.

Runtime control flow is external. Driver code that includes this header can combine these constants with register addresses from related `*_offset.h`/`*_sh_mask.h` headers and access helpers to pack, unpack, read, write, or poll hardware fields.

## State Model

The macros describe hardware state, not software-owned storage. State represented by this chunk includes:

- Gamma LUT configuration and RAM contents for degamma/regamma paths, including RAM A/RAM B region starts, slopes, ends, bases, LUT offsets, and segment counts.
- Color matrix and remap coefficients for input CSC, output CSC, gamut remap, and color output matrices.
- DPP2 and partial DPP3 pipeline control state for clocks, resets, CRC, converter format, cursor format/color, scaler taps/ratios/phases, line-buffer configuration, and memory power gating.
- Perfmon13/perfmon14 counter programming, interrupt status/ack bits, and sampled counter values.

Most values are single-register bitfields. Masks show field width and placement; shifts show how values should be aligned. Several registers pack paired fields, commonly low/high halves at shift `0x0` and `0x10`, or instance-paired region descriptors with LUT offsets and segment counts at `0x0`, `0xc`, `0x10`, and `0x1c`.

## Dependencies

Direct dependencies are implicit include-time dependencies:

- C/C++ preprocessor support for `#define`.
- Consumers must include this header before using the generated macro names.
- Consumers need companion register-address definitions, likely in nearby DCN 1.0 generated headers, because this chunk provides masks and shifts only, not MMIO addresses.
- Consumers need the AMDGPU/DC register access helpers that apply masks and shifts correctly.

There are no local includes or type dependencies in this range. The constants depend on the hardware register specification used to generate `dcn_1_0_sh_mask.h`; correctness cannot be validated from this chunk alone.

## Risks And Fragility

- Boundary incompleteness: line 15008 starts with masks for `CM1_CM_DGAM_RAMB_START_CNTL_R`, while the corresponding register comment and shift macros are outside this chunk. Line 17522 ends before `DSCL3_SCL_BLACK_OFFSET` masks.
- Generated repetition: DPP1/DPP2/DPP3 register layouts are highly repetitive. Copy-generation mistakes in one instance can silently affect only that hardware pipe while looking syntactically valid.
- Mask/shift coupling: consumer code assumes every field mask matches the matching shift. A wrong mask width, missing suffix, or mismatched shift can corrupt adjacent hardware fields.
- Width/sign assumptions: masks use `L` suffix constants, including high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`. Consumer code should treat them as unsigned register masks to avoid signedness surprises on platforms where `long` width/sign behavior matters.
- Read/write side effects: status, pending, ack, memory power, and LUT write-enable fields may have hardware side effects. The header does not encode whether a field is read-only, write-one-to-clear, latched, or timing-sensitive.
- Cross-instance assumptions: equivalent-looking fields across `CM1`, `CM2`, `DPP_TOP2`, `DPP_TOP3`, `DSCL2`, and `DSCL3` should not be manually substituted without verifying the matching register address instance.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `CM1_CM_DGAM_RAMB_START_CNTL_R` is outside this range, including its comment and at least the shift macros for `CM_DGAM_RAMB_EXP_REGION_START_R` and `CM_DGAM_RAMB_EXP_REGION_START_SEGMENT_R`.
- Previous chunk: earlier `CM1_CM_DGAM_RAMA_*` definitions precede this slice and provide context for the RAM A/RAM B symmetry continued here.
- Next chunk: `DSCL3_SCL_BLACK_OFFSET` is incomplete in this range; the masks for `SCL_BLACK_OFFSET_RGB_Y` and `SCL_BLACK_OFFSET_CBCR`, plus subsequent DSCL3 registers, are expected after line 17522.
- Whole-file context: include guards, file provenance comments, and companion macro conventions appear outside this chunk.
- External context: actual register offsets, reset values, access policies, and generated-field provenance are not present in this `sh_mask` slice.
