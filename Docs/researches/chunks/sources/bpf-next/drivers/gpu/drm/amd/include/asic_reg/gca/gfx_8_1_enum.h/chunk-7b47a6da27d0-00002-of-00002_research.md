## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`

This chunk is the tail of a large AMD GFX 8.1 register/packet enum header. It contains hardware-facing numeric constants used to program or decode GPU blocks, especially texture/cache/performance counters, vertex geometry pipeline state, debug block IDs, surface tiling/layout formats, memory/cache policies, and perfmon modes. The file ends with `#endif /* GFX_8_1_ENUM_H */`, so this is a guarded C header fragment.

Important symbols are almost entirely `typedef enum` definitions with fixed hex values. Major groups visible here include:

- `TCC_PERF_SEL`, partially visible, ending with `TCC_PERF_SEL_CLIENT70_REQ` through `CLIENT127_REQ`.
- Texture/cache perf selectors: `TCA_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`.
- TCP policy/config enums: `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, `TCP_DSM_SINGLE_WRITE`.
- Geometry/input assembler/VGT enums: `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_EVENT_TYPE`, `VGT_DMA_SWAP_MODE`, `VGT_INDEX_TYPE_MODE`, `VGT_OUTPATH_SELECT`, tessellation and shader-stage enums.
- Performance counter selectors: `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`.
- Debug address block mappings: `DebugBlockId`, plus coarser grouped variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, `DebugBlockId_BY16`.
- Surface/layout/format enums: `SurfaceEndian`, `ArrayMode`, tiling and bank configuration enums, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, numeric format enums, tile split/sample split/pipe config enums.
- Cache/memory/perf monitor controls: `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_*`.

Dependencies are minimal in this visible chunk: it declares constants only, with no includes, functions, structs, macros beyond `#define GSTHREADID_SIZE 0x2`, and no conditional compilation visible except the closing include guard. Consumers are expected to include this header and use these enum values directly when constructing register fields or decoding hardware state.

Its integration role is ABI/binary-tooling relevant: these values are not abstract application enums but exact hardware encodings. Changing names is source-compatible only if no users depend on them; changing numeric values would alter programmed GPU commands/register fields and can break driver behavior, perf tooling, trace decoding, or debugging. The `*_PERF_SEL` and `PERFMON_*` enums likely map directly to counter select fields, while format/tiling enums map to texture, buffer, render target, depth, and memory layout register fields.

Risks and study notes:

- The chunk starts mid-definition, so the earlier part of `TCC_PERF_SEL` is unavailable here.
- Many enums contain reserved values; those should be preserved exactly and not reused casually.
- Naming style is inconsistent by hardware block (`TA_PERF_SEL_*`, `vgt_perf_*`, `DBG_BLOCK_ID_*`), which likely mirrors generated register specs.
- Several related enums encode similar concepts with different prefixes, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`; they should not be assumed interchangeable despite overlapping values.
- Debug block grouping enums by 2/4/8/16 appear to compress or stride the full `DebugBlockId` map; use the variant matching the relevant register field width or addressing granularity.
- This header is best treated as generated or spec-derived data: edits should be mechanical, audited against the hardware register specification, and tested through compilation plus any driver/perf counter paths that consume the constants.
