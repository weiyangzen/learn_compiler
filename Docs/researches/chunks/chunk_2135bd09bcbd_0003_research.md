# Chunk Research: chunk_2135bd09bcbd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 14866-20401

## Scope

This chunk is a generated-style Navi10 AMDGPU register/header segment. It contains no executable functions, structs with mutable storage, or inline control logic. Its public surface is a large set of C `typedef enum` definitions plus a small group of `#define` constants. These symbols encode numeric values that other AMDGPU register programming, packet construction, performance counter, cache, tiling, texture, rasterization, depth/stencil, SDMA, and address-library code can place into hardware register fields or compare against decoded hardware state.

The first visible line is the tail of the previous `GL1C_PERF_SEL` enum, followed by a complete `GL1CG_PERF_SEL`. The requested range ends inside `ColorTransform`; only `DCC_CT_AUTO` and `DCC_CT_NONE` are visible in this chunk, with the rest of that enum in the next chunk.

## API Surface

### GL1/TP/TCP and GL2 Counter Selectors

- `GL1CG_PERF_SEL` defines GL1CG clock/gate/starvation/request performance event selectors.
- `TA_TC_REQ_MODES` and `TA_TC_ADDR_MODES` define texture-address to texture-cache request and address mode encodings.
- `TA_PERFCOUNT_SEL` defines texture address unit counters for FIFO pressure, gradient/LOD/addresser/aligner/write-path activity, image/buffer/flat wavefront classes, mip/aniso sample buckets, stall sources, XNACK phases, and clock-gating signals.
- `TD_PERFCOUNT_SEL` defines texture data unit counters for sampler/nofilter activity, RAM reads, FIFO fullness, stalls, wavefront instruction categories, border-color behavior, scoreboard pressure, poison reporting, and formatter conditions.
- `TCP_PERFCOUNT_SELECT` defines TCP counters for TA/TD/TCR/UTCL0/GL1/TCC traffic, cache hit/miss/writeback/invalidate classes, tag conflicts, atomic/read/write request classes, and latency events.
- `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, `TCP_DSM_SINGLE_WRITE`, `TCP_DSM_INJECT_SEL`, and `TCP_OPCODE_TYPE` provide small register-field enums for TCP cache policy, watch mode, diagnostic data select/injection, and opcode classification.
- `GL2C_PERF_SEL` is a large GL2 cache/performance selector table covering request type, client channels, coherency/cache policy, hit/miss states, memory/EA/MC traffic, GCR operations, MDC events, CM channel requests, and several FIFO/stall/timeout states.
- `GL2A_PERF_SEL` defines GL2A request/return counters per GL2C slice, including high-priority/burst/stall/return-client and arbitration-collision events.

### GRBM and CP Selectors

- `GRBM_PERF_SEL` and `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL` provide global and shader-engine-local busy/clean/activity selectors for major GPU blocks such as CP, CB, DB, PA, SC, SPI, SX, TA, TCP, UTCL, GL2CC, SDMA, and GL1CC.
- `CP_RING_ID`, `CP_PIPE_ID`, and `CP_ME_ID` encode command processor ring/pipe/micro-engine IDs `0..3`.
- `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, and `CP_PERFMON_ENABLE_MODE` define performance monitor state transitions and context-gated enable modes.
- `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, and `CPC_PERFCOUNT_SEL` define graphics/compute command processor frontend, prefetch, and control performance selectors for parser/fetch stalls, GRBM credit pressure, UTCL/TCIU/GCRIU activity, instruction cache hits/misses, packet filters, RCIU/MIU waits, queue activity, and XACK/XNACK events.
- `CP_ALPHA_TAG_RAM_SEL`, `CPF_PERFCOUNTWINDOW_SEL`, and `CPG_PERFCOUNTWINDOW_SEL` select tag RAMs and perfcount windows.
- `CPF_LATENCY_STATS_SEL`, `CPG_LATENCY_STATS_SEL`, and `CPC_LATENCY_STATS_SEL` select max/min/last latency statistic sources for XACK, XNACK, read/write/atomic, and invalidation paths.
- `CP_DDID_CNTL_MODE`, `CP_DDID_CNTL_SIZE`, and `CP_DDID_CNTL_VMID_SEL` define small DDID control field values.
- Macro constants define semaphore response values (`SEM_ECC_ERROR`, `SEM_TRANS_ERROR`, `SEM_RESP_FAILED`, `SEM_RESP_PASSED`), IQ retry/interrupt types, VMID size, and register address ranges for config, user-config, persistent, and context spaces.

### SX, DB, TA, TVX, and PA/Raster Enums

- `SX_BLEND_OPT`, `SX_OPT_COMB_FCN`, and `SX_DOWNCONVERT_FORMAT` encode shader export/blend/downconvert options.
- `SX_PERFCOUNTER_VALS` defines SX/DB/PA-related counters for idle, request, position/color starvation/stall, per-DB and per-MRT blend-bypass/destination-read/discard/single/double-quad counters, index path counters, clock gates, and split mode.
- DB state enums include `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, `DbPSLControl`, and `DbPRTFaultBehavior`. These map depth/stencil, z-ordering, summary, conservative export, page state logic, and PRT fault behavior fields to numeric register values.
- `PerfCounter_Vals` is a large DB performance selector table spanning SC/DB tile and quad traffic, DB/CB/SX interfaces, depth/stencil/z/plane caches, flush/decompress/summarize operations, pre-z/post-z passes, DFSM stalls/flushes, PRT sends, lquad formats, and context/EOP completions.
- `RingCounterControl`, `DbMemArbWatermarks`, `DFSMFlushEvents`, `PixelPipeCounterId`, `PixelPipeStride`, and `FullTileWaveBreak` provide supporting DB counter and flush/register-field values.
- TA texture and vertex enums define sampler/resource fields: `TEX_BORDER_COLOR_TYPE`, `TEX_BC_SWIZZLE`, `TEX_CHROMA_KEY`, `TEX_CLAMP`, `TEX_COORD_TYPE`, `TEX_DEPTH_COMPARE_FUNCTION`, `TEX_DIM`, `TEX_FORMAT_COMP`, `TEX_MAX_ANISO_RATIO`, `TEX_MIP_FILTER`, `TEX_REQUEST_SIZE`, `TEX_SAMPLER_TYPE`, `TEX_XY_FILTER`, `TEX_Z_FILTER`, `VTX_CLAMP`, `VTX_FETCH_TYPE`, `VTX_FORMAT_COMP_ALL`, and `VTX_MEM_REQUEST_SIZE`.
- TVX enums define combined texture/vertex data format and instruction fields: `TVX_DATA_FORMAT`, `TVX_DST_SEL`, `TVX_ENDIAN_SWAP`, `TVX_INST`, `TVX_NUM_FORMAT_ALL`, `TVX_SRC_SEL`, `TVX_SRF_MODE_ALL`, and `TVX_TYPE`.
- `PH_PERFCNT_SEL` is a very large PA/primitive-hub performance selector table. It is organized as repeated `PH_SCn` and `PH_SCn_PAm` groups for SC instances and PA FIFOs, with counters for arbitration, FIFO read/write/full/empty, event/EOP/FPOV/LPOV signals, dealloc reads, graphics-pipe transitions, and credits.
- `SU_PERFCNT_SEL` defines PA/SU/clip/primitive assembly performance selectors for PASX, clipping/culling, SU input/output primitive categories, state-machine idle/busy/stall states, per-SE primitive/filter/output counters, small-primitive cull buckets, UTC/TC fetch path stalls, index/position return paths, latency bins, UTCL1 events, and NGG/CSB-related events.
- `SC_PERFCNT_SEL` defines scan-converter/per-packer/PBB performance selectors for quad/tiling histograms, HiZ/detail/early-Z counts, packer row/split/control events, PA/SC/SPI/dealloc events, PBB binning and batch-break reasons, POPS/PK overlap, tile interface credit/send events, and backend busy/stall conditions.
- Raster configuration enums (`SePairXsel`, `SePairYsel`, `SePairMap`, `SeXsel`, `SeYsel`, `SeMap`, `ScXsel`, `ScYsel`, `ScMap`, `PkrXsel2`, `PkrXsel`, `PkrYsel`, `PkrMap`, `RbXsel`, `RbYsel`, `RbXsel2`, `RbMap`) encode low-width tile, shader-engine, scan-converter, packer, and render-backend mapping fields.
- `BinningMode`, `BinSizeExtend`, `BinMapMode`, `BinEventCntl`, `CovToShaderSel`, and `ScUncertaintyRegionMode` encode binning, coverage forwarding, and raster uncertainty register fields.

### RMI, PMM/GCR, UTCL1, SDMA, and ADDRLIB

- `RMIPerfSel` defines render-memory-interface counters for busy/clock/window signals, invalidations per VMID, UTCL1 translation and stall states, RB/RMI read/write request and return flows per CID/NACK, TC request/return/credit events, XNACK/PRT/skid/latency FIFO states, ready/return handshakes, and early write acknowledgements.
- `GCRPerfSel` defines global cache request counters for SDMA0/SDMA1/CPG/CPC/CPF clients, split by GL2/GL1 range and size classes, metadata, SQC, TCP, TLB shootdown, virtual/physical/all requests, outstanding clocks, and UTCL2 request/return/credit/filter events.
- `UTCL1PerfSel` defines first-level translation cache counters for requests, hits, misses, bypasses, page-size buckets, UTCL2 requests/outstanding accumulation, credit stalls, MH FIFO/CAM stalls, and range/non-range invalidation requests.
- `SDMA_PERF_SEL` defines SDMA performance selectors for cycle/idle/ring-buffer/IB state, MC read/write, semaphore/interrupt responses, packet count, copy engine path idles/full/stalls, context change, doorbell, invalidation acknowledgements, UTCL2 returns/free/send, L1/L2/MC/meta/TLBI/GCR paths, and tag delay counters.
- ADDRLIB-oriented enums define tiling and memory layout encodings: `NUM_PIPES_BC_ENUM`, `NUM_BANKS_BC_ENUM`, `SWIZZLE_TYPE_ENUM`, `TC_MICRO_TILE_MODE`, `SWIZZLE_MODE_ENUM`, `SurfaceEndian`, `ArrayMode`, `NumPipes`, `NumBanksConfig`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `NumRbPerShaderEngine`, `NumGPUs`, `NumMaxCompressedFragments`, `ShaderEngineTileSize`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- `ColorTransform` begins at line 20399. Only `DCC_CT_AUTO = 0` and `DCC_CT_NONE = 1` are within this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are declaration order and explicit numeric assignments. Consumers include this header and use the integer constants directly in register bitfields, perf counter mux selectors, packet fields, or decode logic.

The practical control flow is external: driver code chooses one of these constants, packs it into a register or packet field, submits it to hardware, and hardware interprets the exact numeric value. Performance-monitor control enums such as `SPM_PERFMON_STATE` and `CP_PERFMON_STATE` name state transitions, but this chunk only defines the constants, not the transition logic.

## State and Data Model

This chunk has no mutable state. Its state model is a collection of stable symbolic names bound to fixed integer values. Important patterns:

- Most small register-field enums are dense ranges from zero.
- Large performance selector enums are dense or mostly dense hardware event mux tables, often grouped by block, client, shader engine, cache, FIFO, or interface.
- Some enums intentionally contain reserved or spare holes, such as `TA_PERF_SEL_RESERVED_*`, `TD_PERF_SEL_RESERVED_*`, `Spare_*`, `SC_RESERVED_*`, and missing numeric regions in SDMA or PA-related selectors. These preserve hardware encodings.
- Many names are globally visible C enumerators, not scoped C++ enum members. Generic names such as `STALL`, `OVERRUN`, `RAW`, `FORCE_OFF`, and `FORCE_ENABLE` can collide with other headers if included into broad translation units.
- Macro constants are untyped and globally visible, so their names and values participate in the preprocessor namespace.

## Dependencies and Integration

This chunk depends only on C enum and preprocessor syntax. It has no includes in the visible range and no local helper macros.

Downstream dependencies are implicit and hardware-facing:

- Register header files likely define bit masks/shifts that expect these exact values.
- AMDGPU command submission, performance counter setup, tracing/debug tooling, and register programming code can use these symbols to avoid magic numbers.
- ADDRLIB and surface-layout code can use the tiling/swizzle/addressing enums to encode or decode GPU memory layout metadata.
- Perf tooling must use selector values that match the target ASIC; using these Navi10 selectors on a different generation may produce wrong counters or invalid programming.

## Risks

- Numeric ABI risk: these constants are hardware encodings. Renumbering, reordering without explicit values, deleting reserved placeholders, or filling apparent gaps can silently program the wrong register value.
- Namespace risk: C enumerators are globally scoped. This chunk includes very generic symbols (`STALL`, `OVERRUN`, `RAW`, `FORCE_*`, `SIZE_*`) and many broad perf names, so future additions can collide with other included headers.
- Type-safety risk: C allows enum constants to be used as integers; the compiler will not prevent a `GL2C_PERF_SEL` value from being passed to a `TCP_PERFCOUNT_SELECT` field if both are ultimately packed as integers.
- Generated-file drift risk: the file appears generated from hardware databases. Manual edits may be overwritten or may diverge from register XML/header generation inputs.
- Partial-chunk risk: this report covers only lines 14866-20401. The previous `GL1C_PERF_SEL` enum begins before this chunk, and `ColorTransform` continues after this chunk. A merged per-file report must reconcile these boundaries.
- Width/range risk: large selectors such as `PH_PERFCNT_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, and `PerfCounter_Vals` exceed 8-bit ranges. Consumers must pack them into fields wide enough for the largest value, not assume byte-sized selector fields.
- Documentation risk: many selector names expose hardware abbreviations without comments. Correct semantic interpretation depends on external AMD register documentation or generated source metadata.

## Unresolved Cross-Chunk References

- `GL1C_PERF_SEL` is already in progress before line 14866; only its final entries and closing brace are visible here. Its full API belongs to an earlier chunk.
- `ColorTransform` begins at line 20399 but is incomplete in the requested range. Lines after 20401 add remaining entries and close the enum.
- The surrounding header likely has include guards, generation provenance, and earlier/later enum families outside this chunk. Those details are needed to describe whole-file ownership and inclusion behavior.
- No call sites are visible in this header chunk. Mapping these enums to concrete registers, masks, and driver paths requires cross-referencing other Navi10 register headers and AMDGPU source files.
