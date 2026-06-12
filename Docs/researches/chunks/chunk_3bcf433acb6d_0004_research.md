# Chunk Research: chunk_3bcf433acb6d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`
Line range: 20494-21073

## Scope

This chunk is the tail of a generated AMD SOC24 enum header. It contains C enum typedefs and one preprocessor constant only; there are no functions, inline helpers, structs, branches, loops, allocations, register accesses, or runtime side effects in this range.

The chunk starts inside `SU_PERFCNT_SEL`, closes that enum, then defines full enum blocks for `RMIPerfSel`, `UTCL1PerfSel`, `GC_EA_SE_PERFCOUNT_SEL`, `LSDMA_PERF_SEL`, and `EFC_SURFACE_PIXEL_FORMAT`. It also defines `ROM_SIGNATURE` and ends at the file include guard terminator.

## APIs And Exported Surface

The exported API is a set of named integer constants used by AMDGPU and related kernel code to select hardware performance events, ROM signatures, and surface/pixel formats. The typedef names are part of the C-visible interface:

- `SU_PERFCNT_SEL`: only the final selectors are visible here, covering additional primitive assembly/scan-converter output events, SE4/SE5 primitive filter/cull/output/null/stall counters, engineering-index new-vertex return counters, and final PA busy status. The enum closes at line 20530.
- `RMIPerfSel`: RMI performance selector values from `RMI_PERF_SEL_NONE` through `RMI_PERF_SEL_CONSUMER_PROBEGEN_DB_RTS_RTR`. These encode request, return, FIFO, credit, stall, inflight, early-write-ack, formatter, reorder FIFO, and probegen events for RB/RMI/TC paths.
- `UTCL1PerfSel`: UTCL1 selector values for requests, hits, misses, UTCL2 returns, stalls, invalidations, page-size return buckets, cache-core request/stall/eviction events, miss-handler routing, invalidation latency/collision cycles, and ALOG events.
- `GC_EA_SE_PERFCOUNT_SEL`: graphics EA/per-shader-engine selector values for DRAM, GMI, IO, SARB, return-valid, probe, MAM, flush, chained request, request-size, latency, busy/stall/starvation/idle, coherent request, and turn-around events.
- `LSDMA_PERF_SEL`: LSDMA selector values for ring-buffer, indirect-buffer, execution, memory-controller, semaphore, interrupt, copy-engine, graphics/RLC/page/context, doorbell, ATCL2/UTCL1, L1/MMHUB request/return, command-operation, busy interval, trigger, ECC, and NACK/error events.
- `ROM_SIGNATURE`: macro value `0x0000aa55`, likely used as the expected BIOS/ROM signature literal.
- `EFC_SURFACE_PIXEL_FORMAT`: EFC surface format IDs covering ARGB/RGBA/RGB/BGR packed formats, YCrCb/YCbCr component orders, 10/12/16-bit variants, float/UNORM/SNORM forms, planar 4:2:0 formats, packed 4:2:2 formats, RGB111110/BGR101111 fixed/float formats, and monochrome formats.

All enum values are explicit hexadecimal constants. Several enums have sparse numeric spaces, so consumers must treat the listed values as hardware ABI values rather than ordinal positions.

## Control Flow

There is no executable control flow in this chunk. The effective flow is declarative:

1. Complete the prior `SU_PERFCNT_SEL` declaration.
2. Publish `RMIPerfSel` constants for RMI-related performance counters.
3. Publish `UTCL1PerfSel` constants for UTCL1 and UTCL2 translation/cache performance counters.
4. Publish `GC_EA_SE_PERFCOUNT_SEL` constants for graphics EA shader-engine performance counters.
5. Publish `LSDMA_PERF_SEL` constants for local SDMA performance counters.
6. Publish the ROM signature macro.
7. Publish `EFC_SURFACE_PIXEL_FORMAT` format IDs.
8. Close the `_soc24_ENUM_HEADER` include guard.

Runtime behavior is supplied by external driver code that includes this header and writes or compares these selector values when programming hardware registers or decoding hardware-provided fields.

## State And Data Model

This chunk does not define mutable software state. It models stable hardware-facing numeric domains:

- Performance counter selector state for SU/PA, RMI, UTCL1, GC EA, and LSDMA units. These constants are likely written into performance-monitor select registers or used to identify counter events.
- Memory and interconnect observation domains, including RB/RMI write and read paths, TC request/return paths, credits, FIFOs, inflight counts, stalls, early acks, and probe-generator handshakes.
- Address-translation/cache observation domains for UTCL1 and UTCL2, including hit/miss counts, invalidation traffic, page-size distribution, cache-core occupancy/stalls, eviction counts, and fault/return categories.
- DMA engine observation domains, including ring-buffer/IB state, memory-controller traffic, semaphore and interrupt response paths, context/doorbell activity, MMHUB traffic, ATCL2/UTCL1 interaction, command-operation timing, ECC, and error generation.
- Display/format contract state through `EFC_SURFACE_PIXEL_FORMAT`, where numeric IDs identify pixel memory layouts and component ordering.

The visible values are not self-describing at runtime. Correct use depends on the register field or firmware structure that expects the corresponding enum space.

## Dependencies

- The file-level include guard and earlier typedef declarations begin outside this range. This chunk only shows the closing `#endif`.
- C consumers depend on this header for typed enum constants, but this chunk itself has no includes, function calls, or macro dependencies other than the surrounding guard.
- The semantic meaning of each selector depends on AMD SOC24 hardware documentation and on sibling register headers that define the performance-counter select registers where these enum values are applied.
- `ROM_SIGNATURE` depends on the standard PC/firmware convention that a valid option ROM starts with signature `0xaa55`; this chunk does not show code that reads ROM contents.
- `EFC_SURFACE_PIXEL_FORMAT` consumers must map these hardware format IDs to display, video, or firmware structures outside this chunk. The enum itself does not define bytes-per-pixel, plane layout, endianness, or DRM fourcc mappings.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits can silently break performance counter programming, firmware/ROM validation, or surface format interpretation while still compiling cleanly.
- Many enum values are sparse. For example, `LSDMA_PERF_SEL` skips from `0x15` to `0x18`, from `0x23` to `0x25`, and from `0x2b` to `0x2e`; `EFC_SURFACE_PIXEL_FORMAT` also has gaps between format groups. Code must not assume dense indexing.
- Multiple enum constants have similar names across read/write directions, CIDs, request/return phases, and component orders. A typo or wrong enum space can select a valid but unrelated hardware event.
- The `RMIPerfSel` and related performance enums include many per-CID values, all-CID values, residency, burst, credit, and stall variants. Call sites should ensure the target counter block supports the selected event and that any CID-selection semantics match the hardware register being programmed.
- Surface format names encode component order and bit significance, but the enum does not provide validation helpers. Mistaking ARGB/RGBA or Cr/Cb order can cause visibly wrong color interpretation even though the numeric value is valid.
- The chunk ends the include guard. Any merge or generated-file regeneration should preserve this closing directive exactly once.

## Unresolved Cross-Chunk References

- Previous chunk content defines the beginning and majority of `SU_PERFCNT_SEL`; this chunk starts at `PERF_OUTPUT_PRIM_4_SC` and only contains the final `SU_PERFCNT_SEL` values plus the closing brace.
- Earlier chunks contain the file prologue, guard definition, and many other SOC24 enum spaces that may be used together with the performance selector enums visible here.
- External register headers and AMDGPU source files determine which select registers accept `RMIPerfSel`, `UTCL1PerfSel`, `GC_EA_SE_PERFCOUNT_SEL`, and `LSDMA_PERF_SEL` values.
- External display, firmware, or EFC code is needed to understand how `EFC_SURFACE_PIXEL_FORMAT` maps to memory layout, scanout/composition behavior, or DRM-visible formats.
