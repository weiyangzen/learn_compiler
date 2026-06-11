# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_enum.h

Source group: `group-001514-f3491ca3d442`
Grouped report: `Docs/researches/groups/group-001514-f3491ca3d442_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_enum.h`
- Purpose: generated semantic companion header for OSS 3.0.1. It defines `typedef enum` value sets for register fields, interrupt client IDs, perf selectors, tiling/layout encodings, formats, cache policy, power states, and debug block IDs.
- Important symbols/configuration: major groups are `IH_CLIENT_ID`, `IH_PERF_SEL`, `SEM_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, `SDMA_PERF_SEL`; debug routing IDs in `DebugBlockId` plus compressed `_BY2/_BY4/_BY8/_BY16` variants; surface/addressing/layout enums such as `ArrayMode`, `PipeConfig`, `NumBanks`, `TileSplit`, `MicroTileMode`; data/format enums such as `SurfaceFormat`, `ColorFormat`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`; and control/power enums such as `PERFMON_COUNTER_MODE`, `TCC_CACHE_POLICIES`, `MEM_PWR_*`.
- Dependencies: also standalone except for C enum support and its include guard. In practice it complements register and bitfield definitions by providing legal encoded values for MMIO programming.
- Integration role: this header turns opaque bitfield integers into named ABI-like constants shared between driver code and hardware programming sequences. It is especially important anywhere software must encode tiling, image/buffer formats, perf counter modes, debug block selection, or SDMA/IH/SEM event selection.
- Risks: reserved entries are numerous and easy to misuse if code assumes dense valid ranges. Some names are very similar but belong to different domains (`ColorFormat` vs `SurfaceFormat`, `BUF_*` vs `IMG_*`, multiple debug block compression schemes). Because values are hardware encodings, changing names or numbers would be ABI-breaking for register programming.
- Study notes: group the enums by concern instead of reading top to bottom: interrupt/perf, debug selection, memory/surface addressing, format encodings, then power/perfmon modes. The format and tiling enums are the highest-value pieces for understanding how this ASIC models images and buffers; the debug/perf enums are key for tracing and profiling paths.
