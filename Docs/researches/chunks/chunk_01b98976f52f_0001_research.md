# Chunk Research: chunk_01b98976f52f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 1-8446

## Scope

This chunk is the opening portion of AMD's generated Navi10 enum header. It contains the file copyright/license block, the outer `_navi10_ENUM_HEADER` include guard, a non-driver-build OpenGL blend-name compatibility block, and the first 780 `typedef enum` declarations through the first line of `DCIO_DIO_OTG_EXT_VSYNC_MUX`.

The content is declaration-only. It defines symbolic constants for hardware register field values used by the AMD GPU/display driver stack; it does not define functions, structs, storage, or executable logic.

## APIs and Constants

- Header-level API:
  - `_navi10_ENUM_HEADER` protects the whole header from multiple inclusion.
  - When `_DRIVER_BUILD` is not defined and `GL_ZERO` is not defined, lines 24-42 define `GL__*` aliases such as `GL__ZERO`, `GL__ONE`, `GL__SRC_ALPHA`, and `GL__ONE_MINUS_CONSTANT_ALPHA` to corresponding `BLEND_*` symbols.
  - `ENUMS_GDS_PERFCOUNT_SELECT_H` protects the first `GDS_PERFCOUNT_SELECT` enum independently from the rest of the file.

- Performance and chip-level enums:
  - `GDS_PERFCOUNT_SELECT` enumerates GDS/GWS performance counter select values across shader engines/shader arrays and GDS operation categories.
  - Early "Chip Enums" include request/fault/cache/memory policy values: `GATCL1RequestType`, `UTCL1RequestType`, `UTCL1FaultType`, `UTCL0RequestType`, `UTCL0FaultType`, `VMEMCMD_RETURN_ORDER`, `GL0V_CACHE_POLICIES`, `GL1_CACHE_POLICIES`, `GL1_CACHE_STORE_POLICIES`, `TCC_CACHE_POLICIES`, `TCC_MTYPE`, `GL2_CACHE_POLICIES`, `MTYPE`, `RMI_CID`, `WritePolicy`, `ReadPolicy`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
  - Surface and memory-layout enums include `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `Hdp_SurfaceEndian`, and several DSM error-injection controls.

- Display/color pipeline enums:
  - `CNVC_CFG` and `CNVC_CUR` define converter enable/bypass/pending states, denorm/truncate, pixel expansion, cursor mode, and `SURFACE_PIXEL_FORMAT`.
  - `DSCL`, `CM`, `DPP_TOP`, `DC_PERFMON`, `HUBP`, `HUBPREQ`, `HUBPRET`, `CURSOR`, `HUBPXFC`, `XFC`, and `XFCP` sections define scaler, color-management LUT/CSC/gamut, display pipe CRC, display perf counter, hub pipe, flip, detile/crossbar, cursor, metadata, and XFC controls.
  - `MPC_CFG`, `MPC_OCSC`, `MPCC`, `MPCC_OGAM`, `DPG`, `FMT`, `OPP_PIPE`, `OPP_PIPE_CRC`, and `OPP_TOP` define multi-plane composition, output color space conversion, alpha/blending, output gamma RAM selection, pattern generation, formatter dithering/clamping/power, and output pipe CRC/clock controls.

- Timing, display output, and IO enums:
  - The `OTG` section is large and covers timing-generator start/disable points, vertical-total controls, trigger A/B source and polarity selection, force-count modes, flow control, stereo/interlace/field indications, snapshot/update locks, DRR, external timing sync, static screen, 3D structure, sync polarity, repetition count, master/update-lock selection, trigger edge/frequency detection, pipe abort, and GSL master mode.
  - `DMCUB`, `RBBMIF`, `IHC`, `DMU_MISC`, and `DCCG` sections define display microcontroller timers/interrupts, invalid-register access type, GPU timer read positions, clock-gating/clock-source selectors, DTO selectors, FIFO/reset status, and vsync counter controls.
  - `HPD`, `DP`, `DIG`, `DP_AUX`, `DOUT_I2C`, `DIO_MISC`, and the beginning of `DCIO` define hotplug interrupt controls, DisplayPort link/video/PHY/secondary-packet/FEC/DSC controls, HDMI/TMDS/DIG/AFMT controls, AUX physical/protocol controls, DDC/I2C arbitration/transaction controls, DIO memory/power/reset/mux controls, and DCIO generic clock/output/backlight/GSL controls.

## Control Flow

There is no runtime control flow. The only compile-time branching is preprocessor gating:

- The whole header is conditionally included by `_navi10_ENUM_HEADER`.
- `GL__*` aliases are only emitted outside `_DRIVER_BUILD` and when `GL_ZERO` is absent.
- `GDS_PERFCOUNT_SELECT` has its own local include guard.

All other declarations are unconditional within the outer header guard. Consumers select behavior by writing these numeric enum values into register bitfields elsewhere in the driver.

## State and Data Model

The chunk creates C enum types and global enumerator names in the translation unit namespace. The state modeled is hardware state, not software-owned memory:

- Boolean enable/disable, assert/deassert, clear/ack/mask, pending/done, and polarity states.
- Multi-choice selectors for clock sources, timing sources, trigger sources, pipe selection, pixel/component encodings, CRC sources, memory power states, tiling/swizzle modes, and cache policies.
- Hardware counter/performance monitor modes and event selectors.
- Display pipeline state for surfaces, flips, color conversion, scaling, composition, timing, link training, HDMI/TMDS/DP packet generation, AUX, I2C/DDC, backlight PWM, and genlock/swaplock.

Numeric assignments are explicit and must be treated as ABI/hardware contract values. Several enums contain gaps, reserved values, duplicate semantic labels, or hardware-specific spellings; those are part of the register contract rather than ordinary C-domain modeling.

## Dependencies

- The `GL__*` alias block depends on `BLEND_ZERO`, `BLEND_ONE`, `BLEND_SRC_COLOR`, `BLEND_ONE_MINUS_SRC_COLOR`, `BLEND_DST_COLOR`, `BLEND_ONE_MINUS_DST_COLOR`, `BLEND_SRC_ALPHA`, `BLEND_ONE_MINUS_SRC_ALPHA`, `BLEND_DST_ALPHA`, `BLEND_ONE_MINUS_DST_ALPHA`, `BLEND_SRC_ALPHA_SATURATE`, `BLEND_CONSTANT_COLOR`, `BLEND_ONE_MINUS_CONSTANT_COLOR`, `BLEND_CONSTANT_ALPHA`, and `BLEND_ONE_MINUS_CONSTANT_ALPHA` being defined by another header whenever the alias block is active.
- The enum values are intended to match Navi10 hardware register specifications and are likely consumed together with generated register offset/mask headers in the same AMDGPU include tree.
- The chunk itself includes no headers and declares no external symbols; dependency direction is primarily outward from other driver code to these enum names.

## Risks

- Global enumerator names are not namespaced beyond their spelling. Generic names such as `ENABLE`, `UNSIGNED`, `SIGNED`, `INT_MASK`, `ARRAY_MODE`, `MTYPE`, `NUM_BANKS`, and `PIPE_CONFIG` can collide with other headers if include ordering or guard coverage changes.
- Because every value is an explicit hardware encoding, changing names, numeric assignments, or reserved entries can silently program incorrect register values.
- The `GL__*` alias block can fail compilation if enabled without the expected `BLEND_*` definitions.
- The chunk boundary splits a declaration: line 8446 contains only `typedef enum DCIO_DIO_OTG_EXT_VSYNC_MUX {`. Parsing or summarizing this chunk in isolation as complete C would be invalid unless the next chunk supplies the enumerators and closing typedef.
- Generated spelling oddities appear in visible APIs, for example `ONE_SHADER_ENGIN`, `ONE_SHADER_ENGINS`, `SURFACE_INUSE_RAED_NO_LATCH`, and `OPP_PIPE_DIGTIAL_BYPASS_CONTROL`. These should not be "fixed" locally without checking all generated users.

## Unresolved Cross-Chunk References

- `DCIO_DIO_OTG_EXT_VSYNC_MUX` begins at line 8446 but its values and closing `} DCIO_DIO_OTG_EXT_VSYNC_MUX;` are outside this chunk.
- The outer `_navi10_ENUM_HEADER` guard is opened in this chunk and closes later in the file.
- Additional `DCIO` enums following external vsync mux, and all later ASIC block enum sections, are outside this chunk and may share naming patterns or semantic families with declarations reported here.
- The actual use sites for these enum values are not in this header chunk; validation requires cross-referencing AMDGPU register programming code and generated register field definitions.
