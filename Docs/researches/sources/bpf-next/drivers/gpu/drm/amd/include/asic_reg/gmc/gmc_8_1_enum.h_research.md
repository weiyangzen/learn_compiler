# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_enum.h

Source group: `group-001482-078cfc35f81c`
Grouped report: `Docs/researches/groups/group-001482-078cfc35f81c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_enum.h`

Defines the numeric enum vocabulary used by GMC 8.1 register fields and packet/config encodings. Unlike the address header, this file captures the legal values written into bitfields for tiling, formats, cache policy, debug block IDs, perf modes, and memory power states.

- Purpose: give stable symbolic names to hardware field encodings; this is also hardware ABI surface, but for register contents rather than register addresses.
- Important symbols/configuration:
  - Surface/layout/tiling: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `TileType`, `MicroTileMode`, `TileSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `MacroTileAspect`.
  - Format encodings: `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`.
  - Debug routing/identification: large `DebugBlockId` plus legacy/downsampled variants `DebugBlockId_OLD`, `_BY2`, `_BY4`, `_BY8`, `_BY16`.
  - Translation/cache/perf/power controls: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, and `MEM_PWR_*`.
- Dependencies visible here: standalone C enums only; consumers must map these values into register bitfields defined elsewhere. The debug block enums clearly relate to debug-indexed hardware blocks named throughout the address map.
- Integration role: shared symbolic layer between register programming code and the raw encodings expected by GMC 8.1 hardware. It reduces magic numbers when composing register values for memory layout, VM/cache behavior, perf monitoring, and diagnostics.
- Risks:
  - These enums are plain C enums, not scoped or width-fixed; accidental mixing across unrelated field domains is possible.
  - Many values are reserved or legacy-compatible; using the wrong generation-specific enum could still compile but program invalid hardware state.
  - Duplicate conceptual domains exist (`SurfaceFormat` vs `IMG_DATA_FORMAT` vs `BUF_DATA_FORMAT`), so callers must pick the exact register-field vocabulary.
- Study notes:
  - Most enums are register field encodings, not generic API abstractions; names like `ADDR_SURF_*` and `DBG_CLIENT_BLKID_*` are clues to the exact hardware bitfield domain.
  - The multiple debug-block enum families suggest different sampling or packing granularities over the same logical block space.
  - Reserved entries are important: they show holes in the encoding space and warn against assuming dense, portable value ranges.
