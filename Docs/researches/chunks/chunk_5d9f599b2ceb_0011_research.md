# Chunk Research: chunk_5d9f599b2ceb_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 24595-27110

## Scope

This chunk is a generated-style slice of the DCN 3.1.4 register shift/mask header. It exports C preprocessor constants for bit positions and bit masks in AMD display-controller hardware registers. There are no functions, structs, enums, storage objects, inline helpers, preprocessor conditionals, or executable statements in this range.

The range contains 2,114 visible `#define` lines across 2,516 source lines. It starts in the middle of the CM1 color-management blending-gamma RAM B start-base definitions and ends in the middle of the CM2 shaper RAM A region descriptor table.

## APIs And Data Defined

The API surface is the global generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: already-shifted mask for that field.

Major visible register groups:

- `CM1_CM_*`: tail of DPP1 color-management definitions, including blending gamma RAM B endpoint/offset/region descriptors, HDR multiplier, memory power control/status, dealpha, coefficient-format selectors, shaper LUT controls and RAM A/RAM B region descriptors, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offsets, and CM test/debug index/data fields.
- `DC_PERFMON11_*`: DPP1 perfmon counter control, counter state, perfmon control, interrupt status/ack fields, and high/low counter readout fields.
- `DPP_TOP2_*`: DPP2 top-level clock enable/gating, soft reset, CRC value/control, and host-read control fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 converter configuration, pixel format, format control, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha, and cursor0 control/color/floating-point scale-bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaler mode/tap/manual replicate/filter-init/filter-ratio fields, DSCL control/update/autocal, overscan, OTG blanking mirrors, recout/MPC size, line-buffer data/memory counters, DSCL memory power/status, and output-buffer control/memory-power fields.
- `CM2_CM_*`: DPP2 color-management definitions, including post-CSC and B-bank post-CSC matrix pairs, gamut-remap and B-bank gamut-remap matrix pairs, bias fields, gamma-correction LUT controls, gamma-correction RAM A/RAM B PWL endpoint/offset/region descriptors, blending-gamma LUT controls, blending-gamma RAM A/RAM B PWL endpoint/offset/region descriptors, HDR multiplier, CM memory power/status, dealpha, coefficient-format selectors, and the beginning of shaper LUT/RAM A definitions.

Common field layout patterns include 16-bit packed pairs at bits 0 and 16, 18-bit or 19-bit PWL base/offset values, 9-bit LUT offsets plus 3-bit segment counts in paired region descriptor registers, single-bit enable/status fields, 2-bit memory power states, 24-bit LUT data fields, full 32-bit data/debug fields, and high-half packed scale/slope values.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated register order:

1. Finish part of the already-open CM1 blending-gamma RAM B register sequence.
2. Complete the remaining CM1 shaper, 3D LUT, memory-power, and debug field definitions.
3. Define DPP1 performance-monitor fields.
4. Define DPP2 top, converter, cursor, and scaler fields.
5. Begin the DPP2 color-management block and proceed through post-CSC, gamut remap, gamma correction, blending gamma, memory power, and shaper fields.
6. Stop inside the CM2 shaper RAM A region table.

Actual sequencing, polling, double-buffering, and MMIO access are supplied by AMD display driver code that includes this generated header and pairs these field masks with register offset macros and register helper APIs.

## State And Data Effects

This slice has no direct state effects. It does not perform MMIO, allocate memory, mutate kernel or driver state, take locks, or emit code.

The constants indirectly control hardware state when consumers compose register writes or decode register reads. The represented hardware surfaces include DPP color pipeline state, shaper and gamma PWL RAM descriptors, 3D LUT programming and readback, color-space conversion matrices, converter formatting and cursor state, scaler ratios and filter setup, line-buffer and output-buffer power state, DPP clock/reset/CRC controls, performance-counter configuration, and CM memory-power controls.

## Dependencies

Visible and inferred dependencies:

- The matching DCN 3.1.4 offset header supplies register-address macros for these field shift/mask definitions.
- AMDGPU display code normally consumes these macros through generated register tables and helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and field-list initialization macros.
- Register instance mappings outside this header connect logical instances such as CM1, DC_PERFMON11, DPP_TOP2, CNVC_CFG2, CNVC_CUR2, DSCL2, and CM2 to the hardware blocks in this ASIC.
- The file depends on generated ASIC register metadata. It does not include semantic enum values, reset defaults, reserved-bit policies, write-one-to-clear rules, or legal programming sequences.
- Consumers must keep this shift/mask header synchronized with the corresponding offset header and any per-ASIC register tables. A version mismatch can compile while targeting the wrong bit fields.

## Risks And Invariants

- Boundary risk: line 24595 is only the mask for `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G__CM_BLNDGAM_RAMB_EXP_REGION_START_BASE_G`; the related comment and shift macro are before this chunk.
- Boundary risk: line 27110 ends after `CM2_CM_SHAPER_RAMA_REGION_4_5__CM_SHAPER_RAMA_EXP_REGION5_LUT_OFFSET_MASK`; the matching `EXP_REGION5_NUM_SEGMENTS_MASK` and later shaper RAM A/RAM B region descriptors continue after this chunk.
- Macro correctness depends on exact generated names. Repeated CM1/CM2, RAM A/RAM B, RGB channel, normal/B-bank, and region-pair patterns make copy-like naming or mask mistakes difficult to detect by compilation alone.
- Packed pair registers require consumers to mask and shift each field exactly. Examples include matrix coefficient pairs, black color channels, scale pairs, 3D LUT data pairs, blanking ranges, recout size, and region descriptors.
- Region descriptor registers are not densely packed: LUT offsets occupy low and high 9-bit fields while segment counts sit at bits 12 and 28. Generic bit-packing assumptions can corrupt adjacent fields.
- Several control registers contain desired mode fields beside current/status fields, such as CM post-CSC, gamut remap, gamma correction, blending gamma, shaper, perfmon state, update pending, and memory power status. Consumers need read/write discipline from higher-level code.
- Memory power force/disable/state fields use narrow 1- or 2-bit masks across CM, shaper, HDR 3D LUT, DSCL line buffer, LUT, and output buffer memories. Unmasked writes can disturb neighboring power-control fields.
- LUT index/data/control registers expose host programming paths. Correct color programming depends on ordering, bank selection, write masks, and update/pending behavior not encoded in this chunk.
- Full-width masks such as `0xFFFFFFFFL`, high-half masks such as `0xFFFF0000L`, and signed-looking high-bit masks require callers to use unsigned-width register helpers consistently.
- This global macro namespace assumes compatible ASIC generated headers. Including a different ASIC family's shift/mask header in the same translation unit can create duplicate definitions or silently wrong layouts.

## Unresolved Cross-Chunk References

- The start of the `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G` register definition is before line 24595.
- Earlier CM1 color-management definitions, including the start of the blending-gamma RAM B sequence and preceding CM1 post-CSC/gamut/gamma controls, are outside this chunk.
- The CM2 shaper RAM A region table continues after line 27110, beginning with the missing mask for region 5 segment count and then later region pairs.
- Later file content, any remaining CM2 shaper RAM B/3D LUT/test-debug definitions, subsequent address blocks, and the final include-guard close are outside this range.
- Numeric meanings of mode/select/current fields, LUT programming order, double-buffer update timing, perfmon event IDs, scaler coefficient semantics, memory-power state meanings, and reset/default values are not encoded here and must be resolved from consumer code or hardware documentation.
