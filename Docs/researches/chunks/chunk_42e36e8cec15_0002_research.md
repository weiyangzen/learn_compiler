# Chunk Research: chunk_42e36e8cec15_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`
Line range: 4751-6858

## Scope

This chunk is the closing slice of the generated GFX 8.0 enum header. It begins inside the already-open `TCC_PERF_SEL` enum with `TCC_PERF_SEL_CLIENT121_REQ` through `TCC_PERF_SEL_CLIENT127_REQ`, closes that enum at line 4758, then defines the remainder of the header's hardware enum API through the closing `#endif /* GFX_8_0_ENUM_H */` at line 6858.

The range is declaration-only C content. It contains no functions, structs, executable statements, or runtime initialization. It defines 106 complete `typedef enum` blocks in this chunk, one visible macro (`GSTHREADID_SIZE`), and about 1,892 enum constants in the requested line range. These constants encode GFX8 hardware field values for texture/cache performance counters, vertex/geometry/tessellation setup, draw dispatch metadata, surface layout and formats, debug block addressing, generic perfmon modes, cache/memory policy fields, and memory power controls.

## APIs And Data Defined

- Continuation of `TCC_PERF_SEL` tail: lines 4751-4758 finish the client-request selector range through client 127. The enum declaration itself starts before this chunk.
- Texture/cache performance selection enums:
  - `TCA_PERF_SEL` maps TCA/TCC crossbar events such as forced holes, TCC requests, double arbitration, and crossbar stalls.
  - `TA_TC_ADDR_MODES`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, and `TCP_PERFCOUNT_SELECT` expose texture address/data/TCP performance counter selector values for FIFO busy cycles, image/buffer/flat wavefronts, coalescing, format-specific traffic, TCC request classes, ATC/GATCL1 events, stalls, latency, XNACK, and clock-gating state.
  - `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, and `TCP_DSM_SINGLE_WRITE` provide small field domains for TCP cache behavior, watchpoint mode, DSM output selection, and single-write enable.
- VGT/IA/WD graphics pipeline enums:
  - `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, source/index/major-mode enums, `VGT_EVENT_TYPE`, DMA swap/buffer/index modes, outpath/group conversion/GS/tessellation/stage-enable enums, and read/distribution policy values.
  - `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, and `WD_PERFCOUNT_SELECT` define performance counter event IDs for vertex/geometry/tessellation flow, PA/SPI handoff, cache hits, busy/stall/starvation events, DMA latency bins, and WD draw/tessellation events.
  - `WD_IA_DRAW_TYPE` and `WD_IA_DRAW_SOURCE` classify draw metadata source/type values.
- Surface, tiling, and addressing enums:
  - `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
  - Later address-library style enums include `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Debug block ID enums:
  - `DebugBlockId` is a GFX8 debug-client block map with dense IDs for DBG, VMC, memory controllers, video blocks, CB/DB/TCC/TCP/TA/TD groups, CP/CPC/CPG/CPF, RLC, GRBM, display-related clients, and reserved slots.
  - `DebugBlockId_OLD` exposes a legacy block-ID map.
  - `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide downsampled/coarser debug block maps.
- Format and render-state enums:
  - `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
  - These include color/depth/stencil surface formats, buffer/image data formats, block compression formats, FMASK formats, SRGB/numeric interpretation, CMASK clear/alpha states, export packing modes, and depth/stencil compare references.
- Memory and performance-control enums:
  - `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.
  - `MTYPE` is directly useful for memory-type fields such as non-coherent, coherent, uncached, and related GFX8 memory policy encodings. `PERFMON_*` values are generic selector modes for counters and streaming performance monitor output.
- `#define GSTHREADID_SIZE 0x2` appears at line 5686 between WD/IA draw source and `SurfaceEndian`.

## Control Flow

This chunk has no local control flow. Its effect is indirect: consumers include the header, select one of these enum constants, shift it into a register bitfield using matching `*_SHIFT`/`*_MASK` definitions, and then write the composed value into GPU-visible state.

The direct in-tree include users visible from this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`, which includes `gca/gfx_8_0_enum.h` with `gca/gfx_8_0_sh_mask.h` and uses `MTYPE_UC`/`MTYPE_NC` to choose default and alternate aperture memory types before shifting them into `SH_MEM_CONFIG`.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`, which includes the same enum and mask headers and uses `MTYPE_UC` and queue memory-type values while composing MQD/HQD control words.

The typical consuming flow is:

1. VI/GFX8 code includes this generated enum header and a matching register mask/shift header.
2. Driver logic chooses an enum value based on API state, queue type, cache policy, format, tiling mode, perf counter target, or debug block.
3. The enum numeric value is shifted into a hardware register field or written as a selector to a performance/debug register.
4. Hardware interprets the value according to the GFX8 register contract.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants become compile-time hardware ABI data. They influence GPU state only when used by other code to program registers or memory descriptors.
- Visible state domains represented here include texture-address/data/cache performance counters, TCP cache policies/watch modes, VGT primitive assembly and shader-stage routing, IA/WD draw setup, surface tiling metadata, image/buffer/color/depth/stencil formats, debug block selection, GATCL1 request type, TCC cache policy, memory type, perfmon counter mode, streaming perfmon mode, and memory power control state.
- Because this is C, enum tags, typedef names, and enumerator identifiers are global to translation units that include the header. The values are not namespaced beyond their textual prefixes.
- Many enums are intended to match fixed register field widths. For example several small domains are 1-4 bit encodings, while large perf counter/debug selector enums extend across many hexadecimal values.

## Dependencies

- The include guard and license/header opening are outside this range; the closing guard is inside this range at line 6858.
- The matching field definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`; this chunk defines values, while that header defines where those values are placed in registers.
- Direct VI KFD consumers include `kfd_device_queue_manager_vi.c` and `kfd_mqd_manager_vi.c`. They combine these enum values with queue, aperture, and MQD state.
- Related generated enum headers such as `gmc_8_1_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and `navi10_enum.h` define similarly named or identical enum domains for other ASIC generations. They are comparison points, not substitutes for the GFX8 values in this file.
- Correct behavior also depends on GFX8 register offset headers and MMIO/MQD write paths outside this chunk. This header provides symbolic field values, not register addresses or write helpers.

## Risks And Invariants

- Numeric values are hardware ABI. Changing a constant can compile cleanly while programming the wrong selector, surface format, cache policy, debug block, or memory type.
- The requested range begins mid-enum. Any chunk-local parser that expects every visible enumerator to be inside a visible `typedef enum` opener must special-case the `TCC_PERF_SEL` continuation at lines 4751-4758.
- The requested range ends with the file's closing include guard. There is no later chunk to repair syntax after line 6858; this final chunk must preserve the closing `#endif`.
- These enum names are broad and generated. Including multiple ASIC enum headers in the same C translation unit can create typedef/enumerator name collisions for generic names such as `SurfaceFormat`, `MTYPE`, `PERFMON_COUNTER_MODE`, `DebugBlockId`, or `ARRAY_*`.
- Reserved values are intentional placeholders. Removing or renumbering `RESERVED_*` entries would shift later values and break hardware field compatibility.
- Duplicate semantic concepts across old/new maps are intentional, especially `DebugBlockId` versus `DebugBlockId_OLD` and the `BY2/BY4/BY8/BY16` variants. They should not be deduplicated as normal software cleanup.
- Format enums with similar names are not interchangeable. `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` have overlapping values but different hardware field contracts and valid ranges.
- `MTYPE_NC_NV`, `MTYPE_NC`, `MTYPE_CC`, and `MTYPE_UC` are small numeric encodings used in memory-policy fields. A wrong value can affect coherency, cacheability, or user queue behavior.
- Performance counter selector enums contain hardware-event IDs, not software counters. They should remain aligned with ASIC documentation and matching perfmon register programming.

## Unresolved Cross-Chunk References

- The declaration start and earlier values of `TCC_PERF_SEL` are in the previous chunk. This chunk only sees client request IDs 121-127 and the closing brace.
- The file's include guard opening, license, and all earlier GFX8 enum domains are outside this chunk.
- Actual register fields that consume these values are in matching `gfx_8_0_sh_mask.h` and register offset headers, not in this chunk.
- Runtime users beyond the direct VI KFD include sites may receive these constants through generated register programming tables or architecture-specific code paths outside this requested range.
- The generator or ASIC register database that produced the enum order, reserved slots, and old/new debug block maps is not visible here, so the authoritative reason for gaps and aliases remains external.
