## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_d.h`

Purpose: register-address map header for AMD GMC 8.2 hardware. It exports `#define` constants mapping symbolic MMIO register names to numeric offsets, so driver code can program memory controller, VM, hub, crossbar, arbitration, performance counters, ATC/ATS, power-gating, and writeback blocks without hardcoding literals.

Important symbols/configuration:
- Core memory-controller and VM setup: `mmMC_CONFIG`, `mmMC_SHARED_*`, `mmMC_VM_*`, `mmVM_*`.
- Arbitration / DRAM timing / fairness knobs: `mmMC_ARB_*`, including timing, credits, refresh, harsh bandwidth control, and grub priority registers.
- Hub / CITF / RPB / XPB / XBAR blocks: `mmMC_HUB_*`, `mmMC_CITF_*`, `mmMC_RPB_*`, `mmMC_XPB_*`, `mmMC_XBAR_*`; these suggest multiple internal request-routing and buffering stages.
- Address translation and ATS/IOMMU-facing control: `mmATC_*`, `mmVM_INVALIDATE_*`, protection-fault and aperture registers.
- Perf instrumentation: `*_PERFCOUNTER_LO/HI`, `*_PERFCOUNTER*_CFG`, `*_RSLT_CNTL`.
- Power-management / save-restore: `mmGMCON_*`, `mmMC_MEM_POWER_LS`.
- Multimedia writeback/MMCIF windows: repeated `mmMCIF_WB*` aliases for WB0/WB1/WB2 show per-instance register spacing.

Dependencies:
- Pure preprocessor header; no code or structs.
- Consumers must know the matching register field layouts from companion mask/shift headers and the correct ASIC generation. On its own, this file only gives offsets, not bit semantics.
- Depends on low-level register read/write helpers elsewhere in the driver stack.

Integration role:
- Serves as ABI-like hardware metadata between software and the GMC 8.2 register interface.
- Likely included by DRM/AMDGPU initialization, VM fault handling, memory training, clock/power management, and debug/perf code.
- Alias patterns such as `mmMCIF_WB_BUFMGR_SW_CONTROL` plus `WB0/WB1/WB2` variants help shared code target broadcast or per-instance paths.

Risks:
- High risk of silent misuse if included for the wrong ASIC family; offsets are generation-specific.
- Duplicate/alias names can hide whether code is touching a generic window or a specific instance.
- No type safety, range checking, or grouping; wrong register writes compile cleanly.
- Large flat namespace makes review difficult and increases copy/paste error risk in driver code.

Study notes:
- Read this as a hardware block inventory: `ARB`, `HUB`, `CITF`, `RPB`, `XPB/XBAR`, `ATC`, `VM`, `GMCON`, `MCIF_WB`.
- Track naming patterns: `CNTL`, `STATUS`, `DEBUG`, `CREDITS`, `RSLT`, `LOW/HIGH_ADDR`, `BASE/LIMIT`.
- The repeated VM and ATC fault/aperture registers are the most relevant for address translation flow; perfcounter groups are useful for observability paths.
- Because offsets are numeric contracts with hardware, treat this file as generated/spec-derived data rather than handwritten logic.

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
