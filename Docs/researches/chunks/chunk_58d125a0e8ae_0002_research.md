# Chunk Research: chunk_58d125a0e8ae_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`  
Line range: 4781-6280

## Scope

This chunk is the final 1,500 lines of `gfx_7_2_enum.h`, a C header of AMD GFX 7.2 ASIC register enumeration values. It starts in the middle of `typedef enum VGT_EVENT_TYPE` and runs through the final `#endif /* GFX_7_2_ENUM_H */`, so this chunk includes both completed enum definitions and the file's include-guard close.

The chunk exports compile-time constants only. There are no functions, structs, dynamic state, or executable control-flow blocks.

## APIs and Declarations

### VGT draw, event, tessellation, and stage enums

- `VGT_EVENT_TYPE` is completed at the start of the chunk. The chunk-visible values cover event opcodes from `CS_PARTIAL_FLUSH = 0x7` through `CONTEXT_SUSPEND = 0x3b`, including cache flush/invalidate events, streamout events, perf counter start/stop/sample events, pipeline-stat events, shader-stage flushes, thread-trace events, pixel-pipe-stat controls, and context suspend.
- `VGT_DMA_SWAP_MODE` maps DMA swap modes: none, 16-bit, 32-bit, and word swap.
- `VGT_INDEX_TYPE_MODE`, `VGT_DMA_BUF_TYPE`, `VGT_OUTPATH_SELECT`, `VGT_GRP_PRIM_TYPE`, `VGT_GRP_PRIM_ORDER`, and `VGT_GROUP_CONV_SEL` define vertex/index DMA and primitive grouping mode fields.
- `VGT_GS_MODE_TYPE`, `VGT_GS_CUT_MODE`, and `VGT_GS_OUTPRIM_TYPE` define geometry-shader operating modes, cut sizes, and output primitive kinds.
- `VGT_CACHE_INVALID_MODE`, `VGT_TESS_TYPE`, `VGT_TESS_PARTITION`, `VGT_TESS_TOPOLOGY`, and `VGT_RDREQ_POLICY` define VGT cache invalidation, tessellation, and read-request policy values.
- `VGT_STAGES_LS_EN`, `VGT_STAGES_HS_EN`, `VGT_STAGES_ES_EN`, `VGT_STAGES_GS_EN`, and `VGT_STAGES_VS_EN` define the enabled/repurposed state for local, hull, export, geometry, and vertex shader stages.

### Performance counter selectors

- `VGT_PERFCOUNT_SELECT` is a large selector enum for VGT performance counters. It covers SPI ES/GS/VS/LS/HS vertex or wave events, PA clip events, cache hits, stall reasons, busy signals, shader-stage flush/done latency, tessellation signals, and high-water marks.
- `IA_PERFCOUNT_SELECT` defines input-assembler performance events such as MC latency bins, IA busy/stalled signals, DMA return, and shift-starved pipe events.
- `WD_PERFCOUNT_SELECT` defines work distributor events for RBIU FIFO starvation/stalls and WD busy/stalled clock-domain signals.
- `PERFMON_COUNTER_MODE` defines generic performance counter accumulation/sample/window modes.
- `PERFMON_SPM_MODE` defines streaming performance monitor packing and clamp modes.

### Draw and thread constants

- `WD_IA_DRAW_TYPE` defines work-distributor to input-assembler draw packet categories such as DI MM0/MM1, event init/address, min/max index, index offset, and immediate data.
- `GSTHREADID_SIZE` is a macro constant with value `0x2`.

### Surface, tiling, and address configuration enums

- `SurfaceEndian` defines surface endian swap interpretation.
- `ArrayMode` defines linear, 1D/2D/3D tiled, thick/xthick, and partially resident texture array modes.
- `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes` define address-library style tiling and pipe/bank layout encodings.
- `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray` define later surface/address layout encodings.

### Debug block ID enums

- `DebugBlockId` maps debug client block IDs for the GFX 7.2 hardware generation. It includes graphics, command processor, memory controller, video, DMA, cache, shader, display, and monitoring blocks, ending at `DBG_CLIENT_BLKID_RESERVED_LAST = 0x94`.
- `DebugBlockId_OLD` provides an older debug block namespace with `DBG_BLOCK_ID_*` names and a larger historical layout up to `DBG_BLOCK_ID_UNUSED52 = 0xe7`.
- `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide reduced debug block selector tables at coarser grouping factors. These enums retain only every grouped representative from the older block map, with suffixes that identify the grouping granularity.

### Depth, color, buffer, and image formats

- `CompareRef` provides depth/stencil comparison operators: never, less, equal, less/equal, greater, not equal, greater/equal, and always.
- `ReadSize` distinguishes 256-bit and 512-bit reads.
- `DepthFormat`, `ZFormat`, and `StencilFormat` define depth and stencil storage encodings.
- `CmaskMode` defines CMASK clear/expanded/alpha fragment states.
- `QuadExportFormat` and `QuadExportFormatOld` define color export packing modes.
- `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` define render-target, surface, buffer, and image data format values. The image format enum includes block-compression formats and FMASK encodings.
- `BUF_NUM_FORMAT` and `IMG_NUM_FORMAT` define numeric interpretation for buffer and image data, including normalized, scaled, integer, float, SRGB, and UB variants.

### Cache and memory type enums

- `TCC_CACHE_POLICIES` defines LRU, stream, and bypass policies.
- `MTYPE` defines memory-type encodings: `MTYPE_NC_NV`, `MTYPE_NC`, `MTYPE_CC`, and `MTYPE_UC`.

## Control Flow

There is no runtime control flow. The only syntactic progression is a sequence of independent `typedef enum` declarations plus one `#define`, ending with the header guard close. Consumers decide control flow elsewhere by writing these constants into GPU packet/register fields or by comparing hardware field values against these enum names.

The chunk does have compile-time dependency ordering in the plain C sense: each enum type and enumerator becomes visible after its declaration. There are no forward declarations, conditionals, or feature gates inside this line range.

## State and Data Model

The state represented by this chunk is hardware ABI state:

- Enum integer assignments are explicit hexadecimal encodings for GFX 7.2 register fields, packet fields, debug selector IDs, tiling descriptors, surface/image formats, and performance counter selectors.
- The declarations live in C's global enumerator namespace. Type names and enumerator names are exported to every translation unit that includes this header.
- The values are intended to be stable ABI-like constants rather than locally computed program state.
- Reserved entries are intentionally retained in several enums to preserve numeric spacing and hardware encoding compatibility.

## Dependencies

Visible dependencies in this chunk:

- The initial `VGT_EVENT_TYPE` declaration begins before line 4781, so this chunk depends on the preceding chunk for the `typedef enum VGT_EVENT_TYPE {` opener and the low event values `0x0` through `0x6`.
- The `#endif /* GFX_7_2_ENUM_H */` at line 6280 depends on the include guard opened earlier in the file.
- The names and values are hardware-spec dependencies for AMD GFX 7.2. Correctness depends on matching the ASIC register database used by the DRM driver, not on local algorithms in this header.

Likely external consumers, inferred from the header path and naming:

- AMDGPU DRM register programming and packet-building code that includes `gfx_7_2_enum.h` directly or through generation wrappers.
- Code that programs VGT events, performance counters, debug muxes, surface formats, tiling descriptors, cache policy fields, memory type fields, and image/buffer format descriptors.
- Other generated ASIC headers in the same include tree that pair enum values with register field masks and shifts.

## Risks

- Numeric value drift is the main risk. These constants encode hardware-visible values; changing a number, removing a reserved entry, or renaming a selector can silently misprogram registers while still compiling.
- The chunk begins inside `VGT_EVENT_TYPE`. A merged report must combine this with the preceding chunk to avoid presenting the event enum as starting at `CS_PARTIAL_FLUSH = 0x7`.
- The enum names are global C enumerators, not scoped C++ enum classes. Generic names such as `POINTLIST`, `LINESTRIP`, `ARRAY_LINEAR`, `ARRAY_2D`, `FMT_8`, and `EXPORT_UNUSED` may collide with other headers if included in broad contexts.
- Several concepts have overlapping or similar names with different encodings, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`; using the right enum for the right register field is critical.
- Debug block mappings are especially easy to misuse because `DebugBlockId`, `DebugBlockId_OLD`, and the `BY2`/`BY4`/`BY8`/`BY16` variants expose related but non-identical numbering schemes.
- Reserved values are part of the encoding surface. Code that assumes dense valid ranges may accidentally treat reserved values as usable.
- Since this is a generated-style hardware header, manual cleanup or style refactoring could break synchronization with upstream register-generation sources.

## Unresolved Cross-Chunk References

- The opening of `VGT_EVENT_TYPE` and its first constants are outside this chunk, immediately before line 4781.
- The file-level include guard and any license/provenance comments are outside this chunk, above the requested range.
- Consumers that map these enum constants to specific register field masks and shifts are outside this chunk, likely in neighboring generated headers and AMDGPU driver source files.
- No following chunk exists for this file because line 6280 is the final line and closes the include guard.
