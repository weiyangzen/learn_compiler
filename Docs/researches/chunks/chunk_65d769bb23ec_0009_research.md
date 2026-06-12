# Chunk Research: chunk_65d769bb23ec_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 17700-19918

## Scope

This chunk is part of a generated AMD DCN 3.5 register shift/mask header. It contains only preprocessor constants, not executable code. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for display pipeline register fields. The visible register blocks cover the tail of `DC_PERFMON11`, the full visible DPP/CNVC/DSCL/CM instance-2 block, the full visible `DC_PERFMON12` block, the matching instance-3 DPP/CNVC/DSCL/CM block, the full visible `DC_PERFMON13` block, and the beginning of `FMT0`.

## APIs and Data Surface

- Public API surface is macro-only. Consumers include this header and combine these constants with register read/modify/write helpers elsewhere in the AMD DRM display stack.
- Naming convention is stable and machine-oriented: `<register>__<field>__SHIFT` gives the low bit, while `<register>__<field>_MASK` gives the full field mask.
- The chunk exposes field definitions for:
  - `DC_PERFMON11_PERFMON_*` tail fields: counter-off interrupt type, clock enable, run-enable start/stop selection, counter interrupt status/ack bits, counter value high/low read fields, and read selector fields.
  - `DPP_TOP2_*` and `DPP_TOP3_*`: DPP clock gating/test selection, soft reset controls for CNVC/DSCL/CM/OBUF, CRC output fields and CRC control, plus host-read throttling.
  - `CNVC_CFG2_*` and `CNVC_CFG3_*`: surface pixel format, alpha plane enable, format expansion/conversion/bypass/crossbar controls, FP bias/scale per component, color keying, alpha 2-bit LUT, pre-dealpha/pre-realpha, pre-CSC mode and matrix coefficients, coefficient format, and pre-degamma controls.
  - `CNVC_CUR2_*` and `CNVC_CUR3_*`: cursor enable, expansion/mode, width, line-per-chunk, bit-depth conversion, color registers, and FP scale/bias fields.
  - `DSCL2_*` and `DSCL3_*`: scaler coefficient RAM tap select/data, scaler mode/taps, 2-tap controls, manual replication, horizontal/vertical ratios and init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/v-counter, DSCL memory power control/status, and OBUF control/memory power.
  - `CM2_*` and `CM3_*`: color-management control, post-CSC control and coefficient matrices, gamut remap control and matrices, bias fields, gamma-correction LUT index/data/control, RAM A/RAM B gamma region start/end/slope/base/offset/region metadata, HDR multiplier coefficient, CM memory power control/status, dealpha, and coefficient-format fields.
  - `DC_PERFMON12_*` and `DC_PERFMON13_*`: complete visible perf-counter control/state/control2/perfmon-control/value/interrupt macro families for instances 12 and 13.
  - `FMT0_*` beginning: RGB clamp lower/upper fields, dynamic expansion control, FMT control for stereo sync, spatial dither counters, pixel encoding/subsampling, CbCr reduction bypass, double-buffer pending, and the first `FMT_BIT_DEPTH_CONTROL` fields through `FMT_SPATIAL_DITHER_EN_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow lives in external driver code that:

1. Chooses a display block instance, for example DPP/CNVC/DSCL/CM instance 2 or 3.
2. Reads a hardware register.
3. Clears a field using the corresponding `_MASK`.
4. Inserts a value shifted by the corresponding `__SHIFT`.
5. Writes the register back, or reads masked status bits such as `*_UPDATE_PENDING`, `*_MEM_PWR_STATE`, `*_PERFCOUNTER_INT*_STATUS`, or `*_PERFCOUNTER_ACTIVE`.

The macro layout suggests several hardware programming sequences but does not implement them here: DPP clock/reset setup, CNVC pixel-format conversion and pre-CSC programming, DSCL scaler coefficient/init programming, CM post-CSC/gamut/gamma programming, perfmon counter setup/read/ack, and FMT clamp/dither programming.

## State and Register Semantics

- State is hardware-resident. These macros describe bitfields in memory-mapped DCN registers and do not allocate C storage.
- Status-like fields visible in the chunk include `CNVC_UPDATE_PENDING`, `FMT_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DSCL_MEM_PWR_STATE`, `GAMCOR_MEM_PWR_STATE`, `PERFCOUNTER_ACTIVE`, `PERFCOUNTER_CNT[0-7]_STATE`, `PERFCOUNTER_INT[0-7]_STATUS`, and `PERFMON_CNTOFF_INT_STATUS`.
- Write/control fields include clock gates, soft resets, CRC enable/mode/mask fields, CNVC bypass/format/crossbar/dealpha/realpha/pre-CSC controls, scaler ratios/init/update/autocal controls, memory power force/disable selectors, gamma LUT control/index/data fields, perf-counter event/inc/run/interrupt controls, and FMT clamp/dither controls.
- Many coefficient and threshold fields are packed two-per-register into low and high 16-bit halves, for example CSC matrix pairs, color-key low/high values, clamp lower/upper values, and gamma end/slope pairs.
- GAMCOR region descriptors use repeated packed fields: LUT offset in low bits, segment count near bit 12, second region offset starting at bit 16, and second segment count near bit 28.

## Dependencies

- Correct use depends on matching register address definitions, likely from the companion `dcn_3_5_0_offset.h` or other generated ASIC register headers. This chunk only supplies shifts and masks.
- Consumers depend on AMD display register helper macros/functions that apply masks and shifts, usually through generated register-field tables or `REG_GET`, `REG_SET`, `REG_UPDATE`-style helpers elsewhere in the driver.
- The repeated instance numbering (`2`, `3`, `12`, `13`, and `FMT0`) depends on surrounding chunks for the same macro families on adjacent hardware instances.
- Hardware interpretation depends on the DCN 3.5 register specification. The header does not document enum values for fields such as pixel format, CRC source, perf-counter event selection, CSC modes, gamut remap modes, or memory power states.

## Risks and Pitfalls

- Because this is generated hardware ABI data, small mask/shift errors can silently program the wrong bits and cause display corruption, bad color conversion, broken scaling, incorrect perf counters, or power-management faults.
- Several field names are duplicated across instances with only numeric prefixes changed. Manual edits or hand-written consumers are prone to copy/paste errors between instance 2 and instance 3, or between perfmon instances 11, 12, and 13.
- The chunk starts in the middle of `DC_PERFMON11` and ends in the middle of `FMT0_FMT_BIT_DEPTH_CONTROL`; validation must include adjacent chunks before concluding those register families are complete.
- Status and ack fields share nearby bits in perfmon interrupt registers. External code must distinguish read-only status behavior from write-one-to-clear or ack behavior according to the hardware spec; this header does not encode access type.
- Packed fields with high-bit masks such as `0xE0000000L`, `0xFFFF0000L`, and `0x80000000L` rely on consumers treating masks as unsigned register values. Signed interpretation in ad hoc code would be risky.
- Memory power control/status fields for DSCL and CM expose force/disable/state controls; incorrect sequencing around clock gates or soft resets could leave blocks inaccessible or reporting stale state.

## Unresolved Cross-Chunk References

- Lines before 17700 contain the beginning of `DC_PERFMON11`, including earlier `PERFCOUNTER_*` and `PERFMON_CNTL` fields needed to describe that perfmon instance fully.
- Lines after 19918 continue `FMT0_FMT_BIT_DEPTH_CONTROL`; this chunk only reaches `FMT_SPATIAL_DITHER_EN_MASK`, so the remaining dither, temporal, and FRC masks must be resolved in the next chunk.
- Instance 0/1 and later instance definitions for DPP, CNVC, DSCL, CM, PERFMON, and FMT are outside this chunk. Cross-instance consistency should be checked against adjacent chunks rather than inferred from this slice alone.
- Register offsets, access attributes, reset values, enum meanings, and sequencing requirements are not present in this header chunk and must be recovered from companion generated headers and driver code.
