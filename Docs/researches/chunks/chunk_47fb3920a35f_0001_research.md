# Chunk Research: chunk_47fb3920a35f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 1-7651

## Scope

This chunk is the opening 7,651-line slice of the generated Vega10 AMDGPU enum header. It starts with the AMD MIT-style license, opens the `_vega10_ENUM_HEADER` include guard, adds non-driver OpenGL blend alias compatibility macros under `_DRIVER_BUILD`/`GL_ZERO`, defines the guarded `GDS_PERFCOUNT_SELECT` enum, and then declares a large set of typed integer constants for chip, display, audio, scaler, memory, tiling, cache, and performance-monitor register fields.

The range is data-only C header content. It contains no functions, structs, executable statements, dynamic allocation, or runtime control flow. It declares 707 complete `typedef enum` blocks across these visible sections: `GDS DATA_TYPE` (1), `Chip` (74), `AZSTREAM` (14), `BLNDV` (26), `LBV` (10), `CRTC` (136), `FMT` (26), `HPD` (3), `LB` (35), `DIG` (104), `DCP` (125), `DC_PERFMON` (32), `SCL` (28), `SCLV` (4), `DPRX_SD` (2), `AZF0STREAM` (1), `BLND` (26), `AZF0ENDPOINT` (34), and `AZF0INPUTENDPOINT` (26 complete enums before the chunk boundary).

The chunk ends at the comment for `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI enum`; that enum body starts after line 7651 and is outside this report.

## APIs And Data Defined

- The public API surface is C enum types and enumerators whose numeric values match Vega10 hardware register-field encodings. Consumers include the header and use names such as `MTYPE_UC`, `ARRAY_2D_TILED_THIN1`, `ADDR_SURF_MICRO_TILING_DISPLAY`, `PERFMON_COUNTER_MODE_*`, `FMT_*`, `CRTC_*`, `DCP_*`, `AZALIA_F0_*`, and `GDS_PERF_SEL_*` instead of raw field values.
- Lines 24-42 define compatibility aliases `GL__ZERO`, `GL__ONE`, `GL__SRC_COLOR`, and related blend-factor names to corresponding `BLEND_*` enumerators when building outside `_DRIVER_BUILD` and when `GL_ZERO` is not defined. The `BLEND_*` targets are not declared in this slice.
- `GDS_PERFCOUNT_SELECT` is independently protected by `ENUMS_GDS_PERFCOUNT_SELECT_H`. It maps GDS performance counter selectors for address/bank conflicts, write/read buffer events, shader-engine/shader-array GDS operations, atomics, compare-exchange, byte/short operations, GWS release, and GWS bypass.
- The `Chip` section defines memory power controls, address/tile geometry, pixel/color/depth/stencil/surface/buffer/image formats, numeric format modes, FMASK/ASTC encodings, pipe/bank/row tiling, swizzle modes, request/fault types, cache policy and memory type values, RMI client ids, performance monitor modes, and DSM error-injection selectors.
- Display controller sections define register field values for audio streams, vertical and non-vertical blender blocks, line buffers, CRTC timing/interrupt/update-lock/CRC/test-pattern/external-sync/static-screen/3D-structure controls, format conversion and dithering, hot-plug detection, digital link/audio/HDMI/TMDS controls, display controller plane/cursor/LUT/CSC/CRC/GSL/XDMA controls, DC perfmon state/counter controls, scaler controls, scaler-viewport controls, and DisplayPort receiver stream descriptor pixel encoding/depth.
- Audio endpoint sections define Azalia/HDA codec converter and pin widget capability encodings for widget type, left/right swap, power control, digital capability, connection lists, unsolicited responses, processing/striping, format/amplifier overrides, amplifier presence, channel capability, pin EAPD/balanced/input/output/headphone/jack/impedance capabilities, multichannel mode, HBR capability, and the start of the input-endpoint pin capability set.
- Many enum values are simple booleans (`FALSE`/`TRUE`, disabled/enabled, status set/not set), while others are sparse hardware encodings. Examples include CRTC trigger source selectors, CRTC flow-control sources, surface formats, swizzle modes, and perfmon modes.

## Control Flow

There is no runtime control flow in this chunk. The only conditional flow is preprocessor gating:

1. `_vega10_ENUM_HEADER` prevents multiple inclusion of the full header.
2. `_DRIVER_BUILD` and `GL_ZERO` decide whether the `GL__*` blend aliases are emitted.
3. `ENUMS_GDS_PERFCOUNT_SELECT_H` separately prevents duplicate declaration of `GDS_PERFCOUNT_SELECT`.

The consuming runtime flow is indirect. Driver code includes this header, combines these enum values with register shift/mask headers, and writes or decodes packed hardware registers. For example, memory-management code programs MTYPE fields with `MTYPE_UC`, display code tests or sets CRTC/FMT/Azalia fields, and tiling code compares tiling flags against `ARRAY_*` or `ADDR_SURF_*` encodings.

## State And Data Effects

- This header has no mutable state and performs no I/O.
- Its constants affect hardware state only when consumers pack them into register writes or compare them against register/metadata values.
- Memory and VM consumers use visible values such as `MTYPE_NC`, `MTYPE_WC`/`MTYPE_RW`, `MTYPE_CC`, and `MTYPE_UC` to select cacheability/coherency behavior in PTE and hub configuration.
- Surface and display consumers use visible format and tiling values to encode framebuffer metadata, display scanout configuration, color/depth/stencil interpretation, byte swapping, swizzle mode, pipe/bank layout, and macro/micro tiling.
- Display pipeline consumers use the CRTC, FMT, LB/LBV, BLND/BLNDV, DIG, DCP, SCL/SCLV, HPD, and Azalia values to configure timing generation, interrupts, vblank/vline acknowledgements, update locks, dithering, scaling, cursor/plane state, display audio, HDMI/TMDS behavior, and debug/test paths.
- Performance-monitoring constants select counter accumulation modes, sampled performance monitor widths, counter states, off-mask behavior, interrupt modes, and GDS/DC event sources.

## Dependencies

- Direct in-tree includes of `vega10_enum.h` are visible in `amdkfd/kfd_device_queue_manager_v9.c`, `amdgpu/amdgpu_amdkfd_gfx_v9.c`, `amdgpu/gfx_v9_0.c`, `amdgpu/gfx_v9_4_3.c`, `amdgpu/gmc_v9_0.c`, `amdgpu/mmhub_v1_0.c`, `amdgpu/mmhub_v1_7.c`, `amdgpu/mmhub_v1_8.c`, `amdgpu/mmhub_v9_4.c`, `amdgpu/gfxhub_v1_0.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/athub_v1_0.c`, `amdgpu/nbio_v6_1.c`, and `amdgpu/nbio_v7_0.c`.
- Consumers usually pair this enum header with generated offset and shift/mask headers such as `gc/gc_9_4_3_sh_mask.h` or hub/display register headers. Those files supply register names, bit shifts, and masks; this file supplies legal semantic field values.
- Register helper infrastructure such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, SOC15 helpers, and PTE encoding macros turns these enum constants into actual MMIO or page-table state.
- Neighbor ASIC enum headers (`navi10_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and older UVD/SMU enum headers) contain many same type and enumerator names. This header therefore depends on include ordering and guards to avoid duplicate declarations in translation units.
- The `GL__*` aliases depend on `BLEND_*` identifiers from later in this file or from adjacent generated enum content outside this chunk.

## Risks And Invariants

- Numeric values are ABI-like hardware contracts. Changing an enumerator value can silently program the wrong register field while still compiling.
- The type and enumerator names are part of the public compile-time surface. Many consumers rely on bare identifiers, so renaming or removing values is a source-level break.
- Duplicate enum names across ASIC headers are a collision risk. Including multiple ASIC enum headers in one translation unit can fail unless their guards or declarations are coordinated.
- Several enums intentionally have alias or sparse values. `MTYPE_WC` and `MTYPE_RW` both equal `0x1`; trigger/source selectors skip values; reserved values are sometimes named explicitly. Validation must not assume dense, unique, zero-based sequences.
- The visible range starts the full-file include guard but does not close it, so this slice is not a standalone compilable header.
- The line range ends immediately before a new enum body, so chunk-local parsers must not assume the following comment has a matching `typedef enum` within this chunk.
- Generated spelling quirks are observable API. Examples include long Azalia names, `CAPABLILITY`/`PROCESING` spellings, and `_RESERVED` names; correcting them manually would break existing references or generated-header consistency.
- The `GDS_PERFCOUNT_SELECT` enum has its own guard while most other enums do not. That asymmetry appears intentional and should not be normalized without checking all include combinations.

## Unresolved Cross-Chunk References

- The `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI` enum begins after line 7651, along with the remainder of `AZF0INPUTENDPOINT` and all later sections of `vega10_enum.h`.
- The closing `_vega10_ENUM_HEADER` guard is outside this chunk.
- The definitions of the `BLEND_*` names targeted by the non-driver `GL__*` aliases are outside the visible range or in another included generated block.
- Register offsets, shifts, masks, reset values, access rules, and side effects are outside this enum-only slice.
- The hardware database or generator that produced the enum values is not present, so reserved gaps, aliases, and spelling anomalies must be treated as generated input rather than inferred mistakes.
