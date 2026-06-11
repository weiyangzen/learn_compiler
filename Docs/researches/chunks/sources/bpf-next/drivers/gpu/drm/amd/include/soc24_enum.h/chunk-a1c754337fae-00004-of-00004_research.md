## `sources/bpf-next/drivers/gpu/drm/amd/include/soc24_enum.h`

Partial view of an AMD GPU SOC24 enum header containing hardware-facing numeric constants. This chunk is mostly performance-counter selector enums plus a ROM signature constant and EFC pixel format enum. It ends the file with `#endif /*_soc24_ENUM_HEADER*/`.

Important symbols visible:

- `SU_PERFCNT_SEL`: tail end only, with `PERF_*` selectors around primitive output, PASX vectors, SU/CLPR sends, PA busy, and SE4/SE5 primitive filter/output/stall counters.
- `RMIPerfSel`: RMI performance selector IDs from `RMI_PERF_SEL_NONE` through RMI/RB/TC traffic, request/return validity, FIFO state, stalls, credits, TCIW, reorder FIFO, early write acknowledgements, and probe generator signals.
- `UTCL1PerfSel`: UTCL1/TLB performance selector IDs for requests, hits, misses, UTCL2 traffic/returns/faults, invalidations, bypass/filter behavior, page-size buckets, cache-core stalls/evictions, and ALOG events.
- `GC_EA_SE_PERFCOUNT_SEL`: GC EA SE performance selectors for DRAM/GMI/IO request sizing, latency start/end events, SARB activity, MAM/ARAM/DBIT events, flushes, coherent sizes, and turn-around counters.
- `LSDMA_PERF_SEL`: LSDMA performance selectors for cycles, idle/full/empty ring-buffer states, command/IB activity, MC read/write traffic, semaphore/interrupt responses, CE/F32/MMHUB/ATCL2/UTCL1 events, command operation lifecycle, ECC, and NACK generation.
- `ROM_SIGNATURE`: fixed value `0x0000aa55`, likely a ROM magic/signature constant.
- `EFC_SURFACE_PIXEL_FORMAT`: numeric pixel format IDs for RGB/RGBA/ARGB, YCrCb/CbCr variants, planar 4:2:0, packed 4:2:2, fixed/float packed RGB, and monochrome formats.

Dependencies and integration role: this header fragment defines ABI-like hardware register programming values. Consumers likely write these constants into SOC24 GPU registers or tables for perf counter selection, display/encoding surface formats, ROM parsing, or diagnostics. The exact consumers are not visible in the prompt, so usage should be verified by searching symbol references before modifying values.

Risks:

- Numeric values are hardware contracts; renumbering, removing, or reusing values can silently break register programming or tooling.
- Several enums have gaps, for example `LSDMA_PERF_SEL` skips some values; gaps should be preserved.
- The chunk starts mid-enum, so the complete `SU_PERFCNT_SEL` definition and header context are unavailable here.
- Long generated-style enum names are easy to mistype; downstream code may depend on exact spellings.
- Pixel format values are sparse and grouped by layout/bit depth; adding formats requires matching hardware documentation, not just appending sequentially.

Study notes: treat this file as a generated or hardware-spec-derived constant map rather than ordinary application logic. Useful review questions are whether enum names match the relevant SOC24 register docs, whether gaps are intentional, and whether userspace/kernel tooling has parallel copies that must stay synchronized.
