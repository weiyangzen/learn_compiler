## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.c`

- Purpose: DCN2.1 display-mode math engine. It computes feasibility and operating parameters for AMD display pipes: mode support, pipe split/ODM decisions, DISPCLK/DPPCLK/DCFCLK deep-sleep targets, DSC delays, prefetch schedules, VM/PTE/meta fetch timing, urgent/stutter/DRAM-change watermarks, immediate-flip support, and DCC buffering/compression constraints.
- Entry points:
  - `dml21_recalculate()` is the shorter recompute path: `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, `DisplayPipeConfiguration()`, then `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`.
  - `dml21_ModeSupportAndSystemConfigurationFull()` is the exhaustive validator/state search. It iterates SoC voltage states and MPC/DPP split options, derives required clocks/bandwidths, checks support flags, and selects the winning `VoltageLevel`, `DPPPerPlane`, `DISPCLK`, `DCFCLK`, `ReturnBW`, ODM, DSC, and output BPP.
- Important local data models:
  - `Pipe` packages per-plane runtime inputs used by prefetch scheduling: clocks, pixel clock, DPP count, scaler/scan state, 256B block geometry, interlace, cursors, blanking.
  - `HostVM` packages host-VM enablement and page-table level/caching information.
  - Constants: `BPP_INVALID`, `BPP_BLENDED_PIPE`, `DCN21_MAX_DSC_IMAGE_WIDTH`, `DCN21_MAX_420_IMAGE_WIDTH`.
- Major helper groups:
  - DSC/link formatting: `dscceComputeDelay()`, `dscComputeDelay()`, `TruncToValidBPP()`.
  - Prefetch and VM/meta math: `CalculatePrefetchSchedule()`, `CalculatePrefetchSourceLines()`, `CalculateVMAndRowBytes()`, `CalculateMetaAndPTETimes()`, `CalculateFlipSchedule()`.
  - Clock/buffer/watermark derivation: `RoundToDFSGranularityUp/Down()`, `CalculateDCFCLKDeepSleep()`, `CalculateDETBufferSize()`, `CalculateUrgentBurstFactor()`, `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateExtraLatency()`.
  - Pipe shape and compression: `DisplayPipeConfiguration()`, `CalculateDCCConfiguration()`, `CalculateActiveRowBandwidth()`, `CalculatePixelDeliveryTimes()`.
  - XFC/writeback: `CalculateRemoteSurfaceFlipDelay()`, `CalculateWriteBackDelay()`.
- Dependencies visible here:
  - Includes `display_mode_lib.h`, `dml_inline_defs.h`, `display_mode_vba.h`, and this file’s header.
  - Relies heavily on `struct display_mode_lib` and its mutable `vba` sub-struct as the global scratch/output state container.
  - Uses many external DML helpers/macros not defined here: `dml_floor/ceil/round/max/min/max3/min3/min4/max5/log2/print`, `ASSERT`, `DTRACE`, plus external calculations such as `Calculate256BBlockSizes()`, `CalculateWriteBackDISPCLK()`, `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, and `CalculateMinAndMaxPrefetchMode()`.
  - Uses enums from headers for output formats, source formats, swizzle/tiling, scan direction, output encoder, ODM mode, clock-change support, and validation status.
- Integration role:
  - This file is the hardware-policy implementation layer for DML 2.1. It translates plane/timing/SoC inputs already loaded into `mode_lib->vba` into concrete programming-time decisions and support verdicts consumed by the DRM/DC display pipeline.
  - The “full” path appears to be capability validation plus state selection; the shorter recalculation path appears to assume support and recompute runtime-derived values.
- Risks and sharp edges visible in code:
  - Very high side-effect density: most helpers mutate many `mode_lib->vba` fields or out-parameters, so call ordering is critical.
  - Floating-point-heavy hardware formulas with repeated ceil/floor quantization make behavior sensitive to rounding and unit consistency.
  - Large duplicated logic between the “recalculate” path and `dml21_ModeSupportAndSystemConfigurationFull()` increases divergence risk.
  - Several functions mix `double` and integer outputs aggressively; some outputs are silently zeroed on error (`CalculatePrefetchSchedule()`), which can mask root causes unless debug prints are enabled.
  - There are explicit TODO/oddity notes, including a “programming guide mismatch” comment in `CalculateRemoteSurfaceFlipDelay()` and legacy commented logic around cursors/XFC in prefetch timing.
- Study notes:
  - Best reading order: `dml21_recalculate()` or `dml21_ModeSupportAndSystemConfigurationFull()` first, then `DisplayPipeConfiguration()`, `CalculateVMAndRowBytes()`, `CalculatePrefetchSchedule()`, `CalculateWatermarksAndDRAMSpeedChangeSupport()`.
  - The dominant state carrier is `mode_lib->vba`; tracing fields like `DPPPerPlane`, `SwathHeight*`, `PDEAndMetaPTEBytesFrame`, `PrefetchBandwidth`, `UrgentWatermark`, and `ValidationStatus` gives the clearest picture of data flow.
  - The file explicitly warns it is “HW gospel”; maintenance should favor behavioral preservation over style cleanup.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.h`

- Purpose: minimal public interface for the DCN2.1 VBA implementation.
- Important symbols:
  - `dml21_recalculate(struct display_mode_lib *mode_lib);`
  - `dml21_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies:
  - Depends on `struct display_mode_lib` being visible to includers via other headers; this header itself does not include that definition.
  - Protected by include guard `__DML21_DISPLAY_MODE_VBA_H__`.
- Integration role:
  - Exposes the two operational entry points from the `.c` file: a shorter recomputation routine and a fuller mode-support/system-configuration routine.
- Risks:
  - The header provides no contract comments, parameter ownership rules, or constness; callers must know that both functions operate by mutating `mode_lib->vba`.
- Study notes:
  - This header is intentionally thin; most semantic understanding must come from the implementation file and the `display_mode_lib`/`vba` structure definitions in included DML headers.
