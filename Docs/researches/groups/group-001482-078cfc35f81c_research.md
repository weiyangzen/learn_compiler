## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`

Defines the GMC 8.1 register address map as preprocessor constants. This is a pure hardware-description header: no logic, only numeric MMIO/index values that other code can use to program or inspect the memory controller, VM, ATC, hub, arbitration, sequencing, training, and writeback blocks.

- Purpose: provide symbolic names for register offsets and indexed-debug selectors for this ASIC generation; this is effectively part of the hardware/software ABI.
- Important symbols/configuration:
  - Global/control blocks: `mmMC_CONFIG`, `mmMC_SHARED_*`, `mmMC_CG_CONFIG`, `mmMC_CONFIG_MCD`.
  - Memory arbitration and traffic shaping: dense `mmMC_ARB_*` range, including timing, credits, refresh, harsh bandwidth enforcement, and perf counters.
  - Client interface / hub / crossbar: `mmMC_CITF_*`, `mmMC_HUB_*`, `mmMC_XPB_*`, `mmMC_XBAR_*`.
  - VM/ATC address translation: `mmMC_VM_*`, `mmVM_*`, `mmATC_*`, plus VF-specific offsets such as `mmMC_VM_FB_SIZE_OFFSET_VF0..VF15`.
  - DRAM sequencing/training/PHY bring-up: `mmMC_SEQ_*`, `mmMC_IO_*`, `mmMPLL_*`, `mmDLL_CNTL`, `mmMC_BIST_*`.
  - Indexed debug plumbing: `mmMC_SEQ_TSM_DEBUG_INDEX`/`DATA` with `ixMC_TSM_DEBUG_*`, and `mmMC_SEQ_IO_DEBUG_INDEX`/`DATA` with a very large `ixMC_IO_DEBUG_*` selector table.
  - Display/writeback-facing registers: `mmMCIF_WB*` aliases for WB instances 0..2.
- Dependencies visible here: only the C preprocessor and consumers that include the header. Many names are intentionally paired aliases with identical or patterned addresses, for example generic vs per-instance `mmMCIF_WB*` names.
- Integration role: foundational constants layer for low-level code that reads/writes GMC 8.1 registers. The header organizes the visible programming surface by functional subsystem, so later driver code can stay symbolic instead of hardcoding offsets.
- Risks:
  - Numeric correctness is critical; any bad constant is a silent hardware-programming bug.
  - Aliased names and repeated patterns can hide copy/paste mistakes during maintenance.
  - There is no typing or validation; unrelated subsystems can accidentally use the wrong register family.
  - Indexed debug selectors (`ix*`) must match the corresponding index/data register protocol exactly.
- Study notes:
  - Read this as grouped hardware namespaces: `ARB`, `CITF`, `HUB`, `XPB/XBAR`, `ATC/VM`, `SEQ/IO`, `MCIF_WB`.
  - The `mm` prefixes are direct register offsets; the `ix` prefixes are selector values used after writing a debug index register.
  - The header is most useful alongside field-mask/shift definitions and the code that issues the MMIO accesses, which are not shown here.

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
