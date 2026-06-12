# Chunk Research: chunk_c1d14ce6c082_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 17363-19875

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains preprocessor constants only; there are no functions, types, branches, or executable statements. The visible macros describe bit positions and bit masks for display pipeline processor and color-management registers.

The range starts in the final mask of `CM1_CM_BLNDGAM_RAMB_REGION_24_25` and ends after two shift macros for `CM2_CM_SHAPER_RAMB_END_CNTL_G`, so both boundaries split logical register groups. Within the requested range there are 2,115 `#define` lines: 1,058 `__SHIFT` constants and 1,057 `_MASK` constants across 381 visible register-name groups. The one-count imbalance comes from the chunk ending before the masks for `CM2_CM_SHAPER_RAMB_END_CNTL_G`.

## API Surface

The API exposed by this chunk is the conventional AMD register-field macro contract:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Callers use the `__SHIFT` constants to position field values and `_MASK` constants to isolate or clear fields when composing MMIO register writes. The actual register addresses are not in this file; they are expected to come from companion offset/address headers for the same ASIC.

Major visible macro families are:

- `CM1_*`: tail of DPP1 color-management blend gamma RAM B region definitions, then DPP1 color-management controls for HDR multiplier, memory power, dealpha, coefficient format, shaper LUT, 3D LUT, and debug index/data.
- `DC_PERFMON12_*`: DPP1 performance-monitor counter controls, state fields, interrupt/status/ack fields, and low/high counter value fields.
- `DPP_TOP2_*`: DPP2 top-level clock gating, soft reset, CRC value/control, and host-read rate controls.
- `CNVC_CFG2_*`: DPP2 converter configuration for surface format, format expansion/conversion, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR2_*`: DPP2 cursor enable/mode/color and cursor floating-point scale/bias fields.
- `DSCL2_*`: DPP2 display scaler coefficient RAM, scaler mode, tap control, filter ratios and phases, overscan, recout/MPC dimensions, line-buffer format and memory partitioning, memory power, output buffer control, and output-buffer memory power.
- `CM2_*`: DPP2 color-management controls, post-CSC and gamut-remap matrices, bias, gamma-correction RAM A/B, blend-gamma RAM A/B, shaper RAM A/B, shaper LUT, 3D LUT-related state, memory power, dealpha, and coefficient-format fields.

Repeated LUT region registers follow a dense packing pattern: paired region registers such as `*_REGION_0_1` through `*_REGION_32_33` encode two regions per 32-bit register. For these, `LUT_OFFSET` fields usually occupy low bits `0x000001FFL` or high bits `0x01FF0000L`, and `NUM_SEGMENTS` fields use masks such as `0x00007000L` and `0x70000000L`.

## Control Flow

There is no local control flow. Runtime behavior is created by driver code that includes this header and passes these macros to register access helpers, commonly using read-modify-write patterns such as:

1. Read or construct a 32-bit register value.
2. Clear a field with the `_MASK` constant.
3. Shift the new field value by the corresponding `__SHIFT`.
4. Mask and write the value through the relevant DCN register-access path.

The field groups imply higher-level programming sequences outside this chunk:

- Color pipeline setup programs DPP2 format conversion, pre-CSC, post-CSC, gamut remap, gamma correction, blend gamma, shaper, 3D LUT, and dealpha/realpha controls.
- LUT programming uses index/data/control registers plus RAM A/RAM B selector fields, with paired region start/end/base/slope/offset/segment descriptors.
- Scaler programming configures coefficient RAM taps, tap counts, scale ratios, initial phases, overscan, recout size, line-buffer memory, and output buffer behavior.
- Performance monitoring configures event selection and counter modes, then reads low/high counter values and handles interrupt status/ack bits.
- Power management code can force, disable, or poll memory power states for color-management memories, scaler memories, line buffers, and output buffers.

## State And Semantics

The macros are immutable compile-time state describing hardware register layouts. Their semantic value is entirely positional: each mask must match the bit position implied by its paired shift. The constants do not validate field values, sequencing, or hardware readiness.

Several state domains are visible:

- Pipeline identity: `CM1` and `DC_PERFMON12` belong to the DPP1 region visible at the beginning of the chunk; `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` describe DPP2.
- Color state: CSC and gamut-remap matrices pack two 16-bit coefficients per register. Bias and HDR multiplier registers expose fixed-width coefficient fields. Gamma, blend-gamma, shaper, and 3D LUT groups expose index/data/configuration and region-descriptor state.
- Double-buffered or banked LUT state: RAM A/RAM B families and current/select fields imply that software can prepare or select banks while hardware consumes another bank, but the exact commit rules are outside this chunk.
- Update/pending state: fields such as `CM_UPDATE_PENDING`, `CNVC_UPDATE_PENDING`, `SCL_UPDATE_PENDING`, and current-mode fields expose synchronization state between software programming and hardware latch points.
- Power state: `*_MEM_PWR_CTRL` and `*_MEM_PWR_STATUS` fields encode force/disable/mode/state controls for SRAM-backed blocks.
- Diagnostics: CRC controls, performance counters, test debug index/data, and host-read controls expose observability or debug paths rather than normal pixel transformation state.

## Dependencies

This header depends on the rest of the DCN 3.0.2 generated register set:

- The file-level include guard and copyright header are above this chunk.
- Register address/offset headers for DCN 3.0.2 are required to pair these shift/mask macros with actual MMIO addresses.
- AMD DC register access helpers and generated macro tables are required to turn these field macros into reads/writes.
- The hardware programming model for DPP, CNVC, DSCL, CM, LUT RAM, performance monitor, CRC, and memory power blocks determines legal values and sequencing.
- Surrounding chunks for the same file define preceding and following fields for split register groups and other DPP instances.

The constants are likely generated from ASIC register descriptions. The generator and source register database are not visible in this chunk.

## Risks And Edge Cases

- The range begins with only the final mask of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`; the shift definitions and first three masks for that register are in the previous chunk.
- The range ends after the two shift definitions for `CM2_CM_SHAPER_RAMB_END_CNTL_G`; the masks for that register and the following `*_END_CNTL_R` group are outside this chunk.
- Generated paired-region LUT macros are highly repetitive. Copying a field from the wrong instance, region number, channel, or RAM bank would compile cleanly but program the wrong hardware bits.
- Some macro names naturally contain the word `MASK` as part of the register or field name, for example `CM*_CM_SHAPER_LUT_WRITE_EN_MASK__CM_SHAPER_LUT_WRITE_EN_MASK_MASK`. Parsers must split on the final `_MASK` suffix and not assume the first `MASK` token marks the suffix.
- Masks are 32-bit constants with an `L` suffix. Consumers should use unsigned-width-safe register types to avoid sign-extension or promotion issues, especially for high-bit masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFF0000L`.
- Shift/mask pairs do not encode value ranges beyond bit width. Driver code must still clamp or validate enumerated modes, LUT indexes, tap counts, segment counts, power modes, and counter selectors.
- Hardware update ordering is not represented here. Writing LUT data, selector fields, update-pending controls, memory-power controls, or reset bits in an unsafe order can cause visual artifacts, stale state reads, or lost programming even if the bit masks are correct.

## Unresolved Cross-Chunk References

- Previous chunks are needed for the start of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`, earlier `CM1` color-management registers, the containing address block header for the DPP1 CM section, and file-level declarations.
- The following chunk is needed to complete `CM2_CM_SHAPER_RAMB_END_CNTL_G`, continue `CM2_CM_SHAPER_RAMB_END_CNTL_R`, and cover the remaining `CM2_CM_SHAPER_RAMB_REGION_*`, 3D LUT, debug, and subsequent DPP blocks.
- Companion DCN 3.0.2 offset/address headers are needed to map these field names to physical register offsets.
- Driver source that includes this header is needed to identify which fields are actively used, what values are legal, and how update/power/reset sequencing is enforced.
- The generated-register source database is outside this chunk, so this report cannot verify the hardware-level correctness of individual mask values beyond visible shift/mask consistency patterns.
