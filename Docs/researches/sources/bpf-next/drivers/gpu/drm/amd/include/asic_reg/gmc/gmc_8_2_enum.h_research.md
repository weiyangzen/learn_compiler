# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_enum.h

Source group: `group-001483-2b1f72ce559a`
Grouped report: `Docs/researches/groups/group-001483-2b1f72ce559a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_enum.h`

Purpose: enum catalog for GMC 8.2-related hardware encodings. It turns raw bitfield values into named constants for debug routing, tiling/address configuration, surface/format selection, cache and memory types, perf modes, and memory-power control.

Important symbols/configuration:
- Debug block identifiers: `DebugBlockId` plus compressed views `DebugBlockId_BY2/BY4/BY8/BY16`. These encode hardware debug target IDs at different aggregation granularities.
- Surface/layout config: `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `PipeConfig`, `NumBanks`, `BankWidth/Height`, `MacroTileAspect`.
- VM/addressing/cache-related enums: `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `NumGPUs`, `MTYPE`, `GATCL1RequestType`, `TCC_CACHE_POLICIES`.
- Format enums: `SurfaceEndian`, `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`.
- Render/export/compression config: `ColorTransform`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`.
- Perf/power control: `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_*`.

Dependencies:
- Intended to pair with register field programming code and bitfield definitions elsewhere. The enum values are only meaningful when written into matching register fields from headers like the register-address map.
- No local helper functions validate combinations; consumers must know which enum applies to which field.

Integration role:
- Provides symbolic names for hardware encodings used by driver init paths, tiling/surface setup, VM programming, debug tooling, perf monitoring, and memory power state control.
- The existence of both `SurfaceFormat` and separate `BUF_*` / `IMG_*` families suggests different hardware blocks consume related but distinct format namespaces.
- The `_BY2/_BY4/...` debug enums imply driver/debug tooling can address hardware blocks at multiple packing levels rather than only the fully expanded ID space.

Risks:
- Enum names look semantically similar across domains but are not interchangeable, for example `ColorFormat` vs `SurfaceFormat`, `BUF_NUM_FORMAT` vs `IMG_NUM_FORMAT`, or `ArrayMode` vs `SurfaceArray`.
- Many reserved/unused values mean naïve iteration or serialization code can expose unsupported encodings.
- These are C enums with fixed assigned integers but no scoped typing; accidental cross-use still compiles.
- Hardware-specific encodings act like ABI: changing names is harmless, changing values would break register programming.

Study notes:
- Separate the file mentally into four domains: debug IDs, tiling/address config, format encodings, and perf/power control.
- The debug block tables are dense and likely spec-derived; use them as lookup data, not logic.
- `ArrayMode`/`PipeConfig`/bank enums are the key pieces for understanding AMD tiling math and memory layout programming.
- Format families encode both storage shape and numeric interpretation; when reading call sites, check whether code is programming an image path, buffer path, or generic surface field before selecting an enum.
