# Chunk Research: chunk_53245859abf3_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 57010-59530

## Scope

This chunk is generated AMD DCN 2.0.0 register field metadata. It contains C preprocessor `#define` constants for bit shifts and masks, organized by register comments and `addressBlock` comments. There is no executable code, no functions, and no type declarations in this range.

The chunk begins inside the `CM4_CM_SHAPER_RAMB_REGION_24_25` register field list, continues through the end of the DPP4 color-management/performance-monitor section, covers a large DPP5 display pipe section, then enters the HDA/Azalia controller and output stream descriptor masks. It ends inside the `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT` field list.

## APIs and Data Definitions

- The public surface of this chunk is macro constants. Each field generally has a pair of definitions:
  - `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
  - `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as an `L`-suffixed integer literal.
- Lines 57010-57120 complete the visible tail of `CM4` color-management shaper and 3D LUT field masks:
  - The range starts mid-register with `CM4_CM_SHAPER_RAMB_REGION_24_25` masks, then defines complete `CM4_CM_SHAPER_RAMB_REGION_26_27`, `28_29`, `30_31`, and `32_33` region masks.
  - It defines `CM4_CM_MEM_PWR_CTRL2` / `STATUS2`, `CM4_CM_3DLUT_*` mode/index/data/read-write/output normalization/output offset fields, and `CM4_CM_TEST_DEBUG_*` fields.
- Lines 57122-57258 define the `dce_dc_dpp4_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` block as `DC_PERFMON27_*` masks:
  - Counter configuration: `PERFCOUNTER_CNTL`, `CNTL2`, and `STATE`.
  - Perfmon control/status: `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- Lines 57260-57327 define DPP5 top-level display pipe masks:
  - `DPP_TOP5_DPP_CONTROL`, `DPP_SOFT_RESET`, CRC value/control registers, and `HOST_READ_CONTROL`.
- Lines 57329-57431 define DPP5 CNVC masks:
  - `CNVC_CFG5_*` surface pixel format, format control, floating-point bias/scale, color keyer, and alpha LUT fields.
  - `CNVC_CUR5_*` cursor control/color/floating-point scale-bias fields.
- Lines 57433-57668 define DPP5 scaler and line-buffer masks:
  - `DSCL5_SCL_*` coefficient RAM, mode, tap control, horizontal/vertical scale ratios, filter init values, black offset, update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data format, memory control/status, OBUF control, and OBUF memory power control.
- Lines 57670-58978 define the DPP5 color-management block, `CM5_CM_*`:
  - Global color-management controls, input color-space conversion matrices, gamut remap matrices, bias, degamma, blend gamma, shaper, HDR multiplier, memory power, dealpha, coefficient format, 3D LUT, and test/debug masks.
  - The gamma/shaper region registers use dense repeated region-pair fields such as `RAMA_REGION_0_1` through `32_33` and `RAMB_REGION_0_1` through `32_33`, with offset and segment-count fields packed into low and high halves of each register.
- Lines 58981-59117 define DPP5 performance-monitor masks as `DC_PERFMON28_*`, mirroring the `DC_PERFMON27_*` layout from DPP4.
- Lines 59119-59233 define HDA/Azalia controller and endpoint masks:
  - CORB/RIRB pointer, control, status, size, immediate command/response, DMA position base address, and wall clock alias fields.
  - Endpoint/root immediate command input/output data and index fields.
- Lines 59235-59530 define HDA/Azalia output stream descriptor masks for `AZSTREAM0` through part of `AZSTREAM4`:
  - Each complete stream block includes control/status bits, link position, cyclic buffer length, last valid index, FIFO size, stream format, BDL lower/upper base address, and link position alias masks.
  - `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT` is incomplete in this chunk; `SAMPLE_BASE_RATE_MASK` appears immediately after the requested end line.

## Control Flow

There is no runtime control flow in this chunk. The file is a hardware register bitfield map consumed by other C code at compile time.

The only ordering visible here is structural:

1. Register comments identify a register.
2. Shift macros for that register's fields are emitted first.
3. Mask macros for the same fields are emitted after the shifts.
4. `addressBlock` comments delimit hardware sub-blocks such as DPP4 perfmon, DPP5 top/CNVC/DSCL/CM/perfmon, and HDA/Azalia controller/stream blocks.

Any actual read-modify-write sequencing, polling, interrupt handling, LUT programming, or power-management flow is outside this header slice and lives in consumers of these macros.

## State and Side Effects

- The macros encode hardware state layout, not software state. They describe where fields live inside memory-mapped DCN/HDA registers.
- Including this header has no direct side effects beyond adding preprocessor definitions to the translation unit.
- Runtime state implied by the masks includes:
  - Color-management LUT programming state for CM4/CM5 degamma, blend-gamma, shaper, and 3D LUT blocks.
  - DPP5 scaler, line-buffer, OBUF, CRC, cursor, conversion, gamut, and memory power state.
  - DPP4/DPP5 perfmon counter configuration, active state, counted values, overflow flags, interrupt status/ack fields, and high/low counter values.
  - HDA/Azalia command rings, response rings, immediate command status, DMA position, wall clock, endpoint command windows, and output stream descriptor run/error/format/BDL state.
- Several fields are status or acknowledgement bits, for example perfmon interrupt status/ack fields, stream FIFO/descriptor errors, stream buffer completion status, CORB/RIRB status bits, and immediate command busy/status bits. Correct side effects depend on the hardware semantics attached to those fields, not on this header alone.

## Dependencies

- The macros depend on register-name consistency with companion generated headers, especially the corresponding address/offset header for DCN 2.0.0. These masks are useful only when paired with the correct register addresses and register access helpers.
- Consumers are expected to use AMD display register helper macros/functions that combine register offsets, field masks, and shifts to compose or extract field values.
- Naming indicates dependencies on the DCN display pipeline model:
  - `DPP_TOP5`, `CNVC_CFG5`, `CNVC_CUR5`, `DSCL5`, and `CM5` are the DPP5 instance equivalents of earlier DPP instances.
  - `DC_PERFMON27` corresponds to the DPP4 perfmon block, while `DC_PERFMON28` corresponds to the DPP5 perfmon block.
  - `AZSTREAM0` through `AZSTREAM4` represent HDA/Azalia output stream descriptor instances.
- The generated values rely on hardware register specifications. Examples of repeated conventions visible in this chunk include 32-bit full-register masks (`0xFFFFFFFFL`), 16-bit high/low packed fields (`0x0000FFFFL` and `0xFFFF0000L`), and 9-bit LUT offsets plus 3-bit segment counts for region-pair registers.

## Risks and Edge Cases

- The chunk begins in the middle of `CM4_CM_SHAPER_RAMB_REGION_24_25`. The first field for that register, `CM_SHAPER_RAMB_EXP_REGION24_LUT_OFFSET__SHIFT`, is before line 57010. Treating this chunk as an independently complete register inventory would miss that field.
- The chunk ends before `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT__SAMPLE_BASE_RATE_MASK` at line 59531 and before the rest of the `AZSTREAM4` descriptor block. Any per-register analysis must merge with the following chunk.
- This file is generated, highly repetitive, and precision-sensitive. A one-character typo in a mask or shift can route writes to the wrong hardware bits, especially in repeated families such as `CM5_CM_BLNDGAM_*`, `CM5_CM_SHAPER_*`, `DC_PERFMON27/28_*`, and `AZSTREAMn_*`.
- Instance-number similarity is a maintenance risk. `CM4` and `CM5`, `DPP_TOP5`, `DSCL5`, `DC_PERFMON27`, `DC_PERFMON28`, and `AZSTREAM0-4` have near-identical field patterns but refer to different hardware instances.
- Some masks use short literals such as `0xFFFFL`, `0x000FL`, or `0x4000L` while others use full 32-bit forms. Consumers must not infer field width from formatting alone; the associated shift/mask pair is authoritative.
- Several fields look write-one-to-clear, status, or command-trigger related by name, such as interrupt acknowledgements, stream reset/run bits, CORB/RIRB reset/control bits, and immediate command status. This header does not encode access type, volatility, clear semantics, or required ordering.
- Region-pair registers pack two logical regions into one 32-bit register. For example, the low region uses offset bits near `0x0` and segment bits near `0xc`, while the high region uses offset bits near `0x10` and segment bits near `0x1c`. Off-by-one region selection would silently program the neighboring segment.
- BDL lower base address masks split unimplemented low bits from the implemented base address beginning at bit 7. Callers must preserve or intentionally clear alignment bits according to hardware requirements.

## Unresolved Cross-Chunk References

- The opening `CM4_CM_SHAPER_RAMB_REGION_24_25` register definition starts before line 57010, so the full field set for that register is only recoverable from the previous chunk.
- The DPP4 `CM4` section itself also starts before this chunk. This chunk only sees its shaper RAMB tail, memory-power, 3D LUT, and debug registers.
- The following `AZSTREAM4` fields continue after line 59530, including `SAMPLE_BASE_RATE_MASK`, BDL pointer masks, and link position alias masks.
- Later HDA/Azalia stream instances, if present, are outside this range. This chunk cannot confirm whether `AZSTREAM5+` follow the same pattern.
- Actual software consumers, access helpers, register offsets, and hardware access ordering are outside this header slice. Cross-check companion generated offset headers and AMD display driver code before changing or interpreting these constants as behavior.
