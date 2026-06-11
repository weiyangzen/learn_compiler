## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h`

Partial-view note: this chunk is the tail of a generated hardware enum header for AMD DCE 11.0. Its purpose is to give symbolic names to register field encodings used elsewhere in the DRM/AMDGPU stack. The content is ABI-like: the numeric values are the interface to hardware, so stability and exactness matter more than code structure.

Important symbols/configuration:
- `DebugBlockId` plus `DebugBlockId_BY2/_BY4/_BY8/_BY16` enumerate debug/perf routing targets at different aggregation granularities. Names like `TCP*`, `TCC*`, `TA*`, `TD*`, `LDS*`, `SPS*` imply shader/cache/texture pipeline blocks; `_BY*` variants look like compressed views for wider instance grouping.
- Surface/address configuration enums define tiling/layout encodings: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `MacroTileAspect`, `TileSplit`, `SampleSplit`, `MicroTileMode`.
- Format enums define how registers describe memory/image formats: `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, plus `CmaskMode` and export formats.
- Cache/perf/memory policy enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_*`.
- Display-control enums cover hotplug/debug/reset/I2C/blender control: `HPD_INT_*`, `DPDBG_*`, many `*_SOFT_RESET`, `DCO_DBG_*`, `DOUT_I2C_*`, `BLNDV_*`.

Dependencies and integration role:
- No executable logic appears here; this header depends only on C enum semantics and an include guard.
- Its real consumers are register-definition macros, MMIO pack/unpack helpers, display engine code, tiling/address library code, performance/debug plumbing, and I2C/DDC/display pipeline control paths elsewhere in the driver.
- The repeated “reserved” and “unused” members show this file mirrors hardware bit encodings directly rather than offering a normalized software API.

Risks:
- Renumbering, deleting, or “cleaning up” reserved/unused entries would silently break register programming.
- Similar-but-distinct enums (`ColorFormat` vs `SurfaceFormat`, `BUF_*` vs `IMG_*`, `DebugBlockId` vs `_BY*`) make misuse easy if types are erased or cast loosely.
- Generated naming is inconsistent in places (`TCAA` vs `TCA`, `DIGA_FE`/`DIGA_BE`, long `DOUT_I2C_*` spellings), which raises copy/paste risk in call sites.
- Partial chunk only: relationships to earlier enums/macros in the same file are not visible here.

Study notes:
- Read this as a hardware vocabulary file, not hand-authored business logic.
- Grouping by subsystem helps: debug block routing, surface/tiling, format encoding, perf/cache/memory policy, display/reset/I2C/blending.
- When tracing a register field in driver code, matching the exact enum family is critical because many values overlap numerically but mean different things.
