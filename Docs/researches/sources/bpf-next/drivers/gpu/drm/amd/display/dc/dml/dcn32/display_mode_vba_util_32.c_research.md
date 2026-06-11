# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.c

Source group: `group-001409-87a47cbd7e41`
Grouped report: `Docs/researches/groups/group-001409-87a47cbd7e41_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.c`

Purpose: DCN3.2 display-mode utility implementation for AMD DML/VBA calculations. This file is a large numeric kernel for mode validation and programming support: link/DSC timing, swath sizing, DET/compressed buffer partitioning, VM/PTE/meta request geometry, prefetch/flip scheduling, watermark/stutter analysis, DCFCLK/DPPCLK/DISPCLK derivation, and MALL-based p-state handling.

Important symbols and configuration:
- `DCN32_MAX_FMT_420_BUFFER_WIDTH` gates 4:2:0 ODM decisions.
- Core helper families:
  - DSC/link: `dml32_dscceComputeDelay`, `dml32_dscComputeDelay`, `dml32_TruncToValidBPP`, `dml32_RequiredDTBCLK`, `dml32_DSCDelayRequirement`, `dml32_CalculateOutputLink`.
  - Clocking/pipe allocation: `dml32_CalculateODMMode`, `dml32_CalculateRequiredDispclk`, `dml32_RoundToDFSGranularity`, `dml32_CalculateDPPCLK`, `dml32_CalculateDCFCLKDeepSleep`, `dml32_CalculateWriteBackDISPCLK`.
  - Surface geometry/buffering: `dml32_CalculateBytePerPixelAndBlockSizes`, `dml32_CalculateSwathWidth`, `dml32_CalculateSwathAndDETConfiguration`, `dml32_CalculateDETBufferSize`, `dml32_CalculateMaxDETAndMinCompressedBufferSize`.
  - VM/DCC/meta/PTE: `dml32_CalculateVMRowAndSwath`, `dml32_CalculateVMAndRowBytes`, `dml32_CalculateMetaAndPTETimes`, `dml32_CalculateVMGroupAndRequestTimes`, `dml32_CalculateDCCConfiguration`.
  - Scheduling/watermarks: `dml32_CalculatePrefetchSchedule`, `dml32_CalculateFlipSchedule`, `dml32_CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `dml32_CalculateStutterEfficiency`, `dml32_CalculateUrgentLatency`, `dml32_CalculateUrgentBurstFactor`, `dml32_CalculateTWait`.
- Policy enums drive most branches: rotation, swizzle, source/output format, ODM combine mode, MALL/pstate modes, prefetch support, immediate flip requirement, unbounded requesting policy.
- Debug instrumentation is extensive under `__DML_VBA_DEBUG__`; many functions are intended to mirror spreadsheet/VBA behavior exactly, including comments calling out “VBA_DELTA” and banker’s-rounding quirks.

Dependencies and visible integration:
- Includes local DML headers: `display_mode_vba_util_32.h`, `display_mode_vba_32.h`, `../dml_inline_defs.h`, `../display_mode_lib.h`.
- Relies heavily on DML math helpers/macros such as `dml_min/max`, `dml_floor/ceil/round`, `dml_log2`, `dml_print`, constants like `DC__NUM_DPP__MAX`, `DC__VOLTAGE_STATES`, `__DML_MIN_DCFCLK_FACTOR__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_VBA_MAX_DST_Y_PRE__`.
- Consumes visible external structs/types such as `DmlPipe`, `vba_vars_st`, `SOCParametersList`, `soc_bounding_box_st`; this file acts as the computational backend for higher-level mode support checks and watermark programming.

Integration role:
- This is not device-register code; it is the analytic layer that turns plane/timing/system parameters into feasibility decisions and programmed values.
- Data flow is staged:
  1. derive bytes/block sizes and swath widths,
  2. allocate DET/compressed buffer and decide unbounded request/MALL usage,
  3. compute VM/meta/PTE row geometry,
  4. build prefetch/flip schedules and urgent/prefetch bandwidth demands,
  5. derive clock/watermark/stutter support results.
- Several functions combine per-surface arrays with global SoC limits, so the caller likely orchestrates repeated evaluation across voltage/prefetch states.

Risks and sharp edges:
- Heavy use of mixed `unsigned int`, `double`, and implicit truncation; boundary behavior depends on exact rounding helper semantics.
- Many branches encode hardware rules as magic constants (`8192`, `64`, `128`, `255`, lane rates, FIFO delays, chunk sizes). Any spec drift risks silent misvalidation.
- Division-by-zero protection is inconsistent; some functions explicitly guard clocks/ratios, others assume nonzero caller inputs.
- Some conditions are subtle or suspicious on casual read, e.g. `pixelFormat == dm_n422 || (pixelFormat != dm_444)` collapses to “not 444”, and `doublePlaneCriticalSurface = (ReadBandwidthSurfaceChroma[k] == 0)` reads opposite to the name.
- State is spread across very large parameter lists and parallel arrays; call-site ordering mistakes would be catastrophic and hard to detect.
- Comments note deliberate VBA compatibility and deltas, which means correctness may depend on preserving historical spreadsheet behavior rather than simplifying formulas.

Study notes:
- Read this file by subsystem, not top-to-bottom: DSC/link, pipe clocks, swath/DET, VM/PTE/meta, prefetch/flip, watermarks/stutter.
- `IsVertical()` is a foundational predicate reused across swath, VM row, DCC, and timing math; rotation changes many width/height interpretations.
- DET/compressed-buffer logic is central: `dml32_CalculateSwathAndDETConfiguration()` and `dml32_CalculateDETBufferSize()` determine many later feasibility outcomes.
- `dml32_CalculatePrefetchSchedule()` is the densest routine; it fuses pipeline delay, VM trips, metadata timing, bandwidth cases, and dynamic-metadata constraints.
- For validation work, the `__DML_VBA_DEBUG__` traces are valuable because they expose intermediate quantities matching the formulas and spreadsheet lineage.
