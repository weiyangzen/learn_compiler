## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.c`

- Purpose: DCN2.0 display mode solver for AMD DML. It validates a requested multi-plane display configuration against clocks/bandwidth/buffer limits, then derives operational settings and watermarks: `DISPCLK`, per-plane `DPPCLK`, `DSCCLK`, swath sizes, prefetch schedule, immediate-flip support, DRAM clock-change support, and related latency margins.
- Entry points:
  - `dml20_recalculate()` is the lightweight recompute path. It runs `ModeSupportAndSystemConfiguration(mode_lib)`, derives fabric/DRAM bandwidth, adjusts interlace pixel clock handling, configures pipes, then computes clocks/prefetch/watermarks.
  - `dml20_ModeSupportAndSystemConfigurationFull()` is the full state-space validator/selector. It evaluates all SOC voltage states and MPC-combine modes, checks many support predicates, then chooses the first valid voltage level and populates final runtime selections like `DPPPerPlane[]`, `DISPCLK`, `DCFCLK`, `DRAMSpeed`, `ODMCombineEnabled[]`, `DSCEnabled[]`, `OutputBpp[]`.
- Important symbols/configuration:
  - Constants: `BPP_INVALID`, `BPP_BLENDED_PIPE`, `DCN20_MAX_420_IMAGE_WIDTH`.
  - Clock rounding helpers: `RoundToDFSGranularityUp/Down()` quantize clocks to VCO/DFS granularity.
  - DSC timing: `dscceComputeDelay()` and `dscComputeDelay()` model encoder and pipeline latency; `TruncToValidBPP()` constrains output bpp by link/output/DSC rules.
  - Prefetch model:
    - `CalculatePrefetchSourceLines()` derives source lines and prefill/swath counts.
    - `CalculateVMAndRowBytes()` computes VM metadata, PTE row sizes, macro-tile geometry, and PTE buffer-fit checks.
    - `CalculatePrefetchSchedule()` is the core scheduling function; it computes scaler output position, setup time, metadata/row fetch windows, prefetch BW, prefetch V-ratios, and fails hard by zeroing outputs on schedule violation.
    - `CalculateFlipSchedule()` models immediate flip bandwidth and minimum row-time constraints.
  - Watermark/bandwidth model:
    - `adjust_ReturnBW()` limits usable return bandwidth under DCC/ROB pressure.
    - `CalculateActiveRowBandwidth()`, `CalculateTWait()`, `CalculateRemoteSurfaceFlipDelay()`, `CalculateWriteBackDelay()` feed urgent/stutter/writeback/flip calculations.
  - Pipe sizing: `dml20_DisplayPipeConfiguration()` picks swath heights and DET partitioning from source format, tiling, scan direction, ODM combine, and buffer limits.
  - Major mutable state lives in `mode_lib->vba`; this file is essentially a large equation engine over that struct.
- Dependencies/integration:
  - Includes `../display_mode_lib.h`, `display_mode_vba_20.h`, `../dml_inline_defs.h`.
  - Relies heavily on external math/logging/helpers/macros such as `dml_min/max/max3/max5`, `dml_floor/ceil/round/log2/pow`, `ASSERT`, `DTRACE`, `dml_print`, plus external routines like `ModeSupportAndSystemConfiguration`, `PixelClockAdjustmentForProgressiveToInterlaceUnit`, `Calculate256BBlockSizes`, `CalculateWriteBackDISPCLK`, `CalculateMinAndMaxPrefetchMode`.
  - Uses many enum types from surrounding DML headers: output format/encoder, source format, scan direction, ODM combine, DRAM clock-change support, validation status.
  - Integration role is solver/back-end logic only; no hardware register programming is shown here, but the outputs clearly feed later DC programming decisions.
- Risks/oddities visible in this file:
  - Extremely stateful and mutation-heavy; correctness depends on ordering of writes into `mode_lib->vba`.
  - Several large formula blocks are duplicated between the “full” validation path and the “recalculate” path; drift risk is high.
  - The file explicitly warns it is “HW gospel” and intentionally not idiomatic; refactors are risky even when style looks poor.
  - `TruncToValidBPP()` returns `unsigned int` but DSC branches compute 1/16-step values via floating-point expressions; visible type truncation risk is worth verifying at call sites.
  - There is a visible name mismatch between `ImmediateFlipSupported` and `ImmediateFlipSupport` in the prefetch retry loop condition; this deserves cross-check against the struct definition.
  - Many calculations mix doubles with integer-like fields and magic constants; precision/rounding behavior is part of the algorithm, not incidental.
- Study notes:
  - Read this as a pipeline: support filtering in `dml20_ModeSupportAndSystemConfigurationFull()` -> pipe sizing in `dml20_DisplayPipeConfiguration()` -> operational clock/watermark/prefetch derivation in `dml20_DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`.
  - The key resource bottlenecks modeled are return bandwidth, ROB capacity, DET/LB hiding, VM/PTE traffic, DSC latency, and vblank/prefetch windows.
  - If debugging a mode failure, the fastest path is to inspect the per-check booleans/status in `dml20_ModeSupportAndSystemConfigurationFull()` and the error/zeroed outputs from `CalculatePrefetchSchedule()`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.h`

- Purpose: minimal public header for the DCN2.0 VBA solver implementation.
- Exposed API:
  - `dml20_recalculate(struct display_mode_lib *mode_lib);`
  - `dml20_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies/integration:
  - Assumes `struct display_mode_lib` is already declared by including code before or through transitive headers.
  - Used as the interface boundary between the DML caller and the large implementation in `display_mode_vba_20.c`.
- Risks/study notes:
  - The header exposes only top-level entry points; all meaningful data exchange happens through mutation of `mode_lib->vba`, so understanding the ABI requires the struct definition from surrounding DML headers.
  - No inline docs or type includes are present here; callers must know which path they need: lightweight recompute vs full mode/system validation.
