# Chunk Research: chunk_aac2e6ca1f82_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`  
Line range: 4755-6808

## Scope

This chunk is the final slice of the generated AMD GFX 8.1 ASIC register enum header. It begins inside the large `TCC_PERF_SEL` enum, continues with texture/cache/VGT/IA/WD performance selector enums, graphics primitive and event selector enums, debug block ID maps, surface tiling and format enums, cache/memory/perfmon controls, and memory power controls, then closes the file with `#endif /* GFX_8_1_ENUM_H */`.

The chunk contains no functions, structs, macros, or executable statements. Its API surface is a set of `typedef enum` type names plus enumerator constants whose numeric values are hardware register field encodings.

## APIs And Data Defined

- Completes the tail of `TCC_PERF_SEL`, visible here as `TCC_PERF_SEL_CLIENT70_REQ = 0xc6` through `TCC_PERF_SEL_CLIENT127_REQ = 0xff`. The typedef opening and earlier TCC selector values are outside this chunk.
- Defines texture/cache performance and control enums: `TCA_PERF_SEL`, `TA_TC_ADDR_MODES`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, and `TCP_DSM_SINGLE_WRITE`.
- Defines VGT draw, primitive, tessellation, geometry shader, cache invalidation, shader-stage, event, and performance selector enums: `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_DI_MAJOR_MODE_SELECT`, `VGT_DI_INDEX_SIZE`, `VGT_EVENT_TYPE`, `VGT_DMA_SWAP_MODE`, `VGT_INDEX_TYPE_MODE`, `VGT_DMA_BUF_TYPE`, `VGT_OUTPATH_SELECT`, `VGT_GRP_PRIM_TYPE`, `VGT_GRP_PRIM_ORDER`, `VGT_GROUP_CONV_SEL`, `VGT_GS_MODE_TYPE`, `VGT_GS_CUT_MODE`, `VGT_GS_OUTPRIM_TYPE`, `VGT_CACHE_INVALID_MODE`, `VGT_TESS_TYPE`, `VGT_TESS_PARTITION`, `VGT_TESS_TOPOLOGY`, `VGT_RDREQ_POLICY`, `VGT_DIST_MODE`, `VGT_STAGES_LS_EN`, `VGT_STAGES_HS_EN`, `VGT_STAGES_ES_EN`, `VGT_STAGES_GS_EN`, `VGT_STAGES_VS_EN`, and `VGT_PERFCOUNT_SELECT`.
- Defines input assembler and work distributor enums: `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`, `WD_IA_DRAW_TYPE`, and `WD_IA_DRAW_SOURCE`.
- Defines debug block selector maps: `DebugBlockId` and reduced selector variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Defines surface addressing, tiling, pipe, bank, and multi-GPU configuration enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Defines render/data format and comparison enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Defines cache, memory type, perfmon, array, SIMD, and memory power enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow

There is no runtime control flow in this range. The only C structure is declaration order:

1. The chunk resumes and closes a `TCC_PERF_SEL` declaration that started at line 4576.
2. It declares complete enum typedefs for GFX texture/cache blocks, VGT/IA/WD command and performance domains, debug block IDs, address/format domains, and power/performance controls.
3. It terminates the header include guard at line 6808.

Runtime behavior is indirect: driver code that includes this header can write these values into register fields, compare decoded field values against them, or use them in register programming tables.

## State And Data Effects

- The chunk itself has no storage, mutable state, or side effects.
- Each enumerator is stable hardware-facing metadata. The values are not arbitrary C ordinals; they represent ASIC field encodings for GFX 8.1 register programming.
- Performance selector enums encode observable hardware events, stalls, requests, latencies, wavefront counts, cache events, memory formats, power stalls, clock-gating signals, and XNACK/GATCL1 events.
- VGT/IA/WD enums encode draw sources, primitive topology, index size, DMA buffer type, shader-stage routing, tessellation parameters, geometry shader modes, synchronization events, cache flush events, thread trace events, and performance counters.
- `DebugBlockId` maps debug/performance infrastructure block IDs across many GPU blocks, including GRBM, SQ, SDMA, SPI, PA, CP, SX, TCA/TCC, MCC, CB, DB, TCP, SPS, TA, TD, LDS, and reserved/unused slots. The reduced `*_BY2`, `*_BY4`, `*_BY8`, and `*_BY16` variants expose coarser block selections rather than aliasing every base member.
- Format and tiling enums describe memory layout and interpretation for color, depth/stencil, buffer, image, FMASK, compressed BC/ETC/APC/CTX formats, tile split, pipe/bank layout, endian swapping, numeric conversion, and color transform behavior.
- Memory and perfmon enums encode cache policy, memory type, counter mode, streaming performance monitor mode, surface arrays, SIMD count, and memory power force/disable/selection controls.

## Dependencies

- This range depends on the rest of `gfx_8_1_enum.h` for the license/prologue, include guard opening, and all enum definitions before line 4755.
- The first visible lines are not syntactically standalone C because they are inside the `TCC_PERF_SEL` enum opened at line 4576.
- Consumers are expected to be AMDGPU GFX 8.1 register programming code and generated register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`, especially companion offset, shift, and mask headers that identify fields where these enum values are written.
- Several enum names and enumerator names are generic across AMD generated headers, such as `PERFMON_COUNTER_MODE`, `VGT_EVENT_TYPE`, `SurfaceFormat`, `ArrayMode`, `DebugBlockId`, and `MTYPE`. Inclusion strategy must avoid combining conflicting generated enum headers in a single C namespace.
- Numeric values must match the ASIC register database used to generate GFX 8.1 headers. No local assertions in this chunk verify that values fit the target bitfield masks.

## Risks And Invariants

- Numeric stability is the primary invariant. Reordering, renumbering, deleting reserved values, or "cleaning up" spelling/case would silently change hardware programming semantics or break source compatibility.
- The chunk boundary can mislead standalone parsers: line 4755 is a continuation of `TCC_PERF_SEL`, while the `#endif` at line 6808 belongs to an include guard opened outside the chunk.
- Many enums are sparse or contain reserved values, including `PERFMON_COUNTER_MODE_RESERVED = 0xf`, `ColorArray` with no `0x2` member, format reserved slots, and numerous `DBG_BLOCK_ID_UNUSED*`/`RESERVED*` entries. Consumers must not assume dense ranges unless the specific field defines them that way.
- Similarly named format domains are not interchangeable. `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` overlap in names and sometimes numeric values, but each targets different register fields.
- Reduced debug block ID enums are not arithmetic projections that can be generated safely from `DebugBlockId` without the hardware map. They preserve specific representative and reserved positions for different selection granularities.
- Some constants represent active GPU operations or synchronization events, such as cache flushes, partial flushes, context done, thread trace start/stop, and memory power force states. Incorrect use can cause hangs, lost synchronization, bad profiling data, display/render corruption, or power-management failures.
- Public enumerator names are unscoped C identifiers. Names like `POINTLIST`, `LINESTRIP`, `TRISTRIP`, `ARRAY_LINEAR`, and `FMT_INVALID` are collision-prone when this generated header is included with other enum headers.

## Unresolved Cross-Chunk References

- The beginning of `TCC_PERF_SEL` is outside this chunk. It starts at line 4576 and includes selectors before `TCC_PERF_SEL_CLIENT70_REQ`; line 4754 immediately before this range is `TCC_PERF_SEL_CLIENT69_REQ = 0xc5`.
- The file prologue, include guard opening, and all earlier enum families in `gfx_8_1_enum.h` are outside the requested range.
- Actual register fields that consume these values are not visible here. They require sibling GCA/GFX 8.1 offset, shift, and mask headers plus AMDGPU code that writes those fields.
- The hardware specification or generator source that proves these encodings is not included in the chunk.
- No compile-time checks in this range tie enum values to field widths, mask constants, or supported ASIC variants.
