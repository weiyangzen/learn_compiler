## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.c`

Purpose: DCN3.2 display mode validation/orchestration logic. This file does not implement low-level formulas itself; it sequences many `dml32_*` helpers to derive mode support, clocking, DET/swath layout, prefetch/flip feasibility, watermarks, bandwidth budgets, and final per-state selections in `mode_lib->vba`.

Important symbols/configuration:
- `dml32_recalculate()`: lightweight recompute entrypoint. Runs `ModeSupportAndSystemConfiguration()`, updates DET/compressed-buffer sizing, adjusts progressive/interlace state, then runs the large performance/prefetch/watermark pass.
- `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`: central post-configuration pipeline. Computes DISPCLK/DPPCLK/DSCCLK, byte-per-pixel and swath geometry, read/write bandwidth, DCFCLK deep sleep, VM/PTE/meta row parameters, urgent latency/burst factors, prefetch schedule search, immediate flip support, watermarks, delivery times, DCC config, vstartup adjustments, and stutter efficiency.
- `mode_support_configuration()`: collapses many boolean support checks into final `ModeSupport[i][j]` per voltage state and MPC-combine choice.
- `dml32_ModeSupportAndSystemConfigurationFull()`: full search across SOC states and 2 MPC-combine modes. Builds required pipe/ODM/DSC/link settings, DET/swath state tables, return bandwidth, prefetch feasibility, DRAM/FCLK change support, pitch/cursor/viewport checks, then chooses the winning voltage state and writes final active configuration back to `mode_lib->vba`.

Dependencies:
- Heavy reliance on `struct display_mode_lib` and especially `mode_lib->vba` / `struct vba_vars_st` as a giant shared state bag.
- Uses many helpers from DML headers: clock calculations, DET/swath sizing, VM/PTE/meta modeling, bandwidth and watermark math, flip scheduling, stutter efficiency, ODM/link/DSC selection.
- Depends on enums/macros such as `dm_420`, `dm_odm_combine_mode_*`, `dm_use_mall_*`, `dm_immediate_flip_*`, and constants like `DC__NUM_DPP`.

Integration role:
- This is the policy layer joining hardware/display constraints with DML math kernels.
- Produces the configuration that higher AMD DC code can query: chosen voltage level, clocks, DPP/ODM/DSC usage, watermarks, immediate flip capability, and support/failure booleans.
- State-space structure is explicit: per voltage state `i`, per “MPC combine” branch `j`, then final selection copied into flat runtime fields.

Risks:
- Extremely stateful and mutation-heavy; correctness depends on call ordering and on many arrays being populated before later phases consume them.
- Uses large nested loops over surfaces/states plus iterative prefetch search; subtle off-by-one/state carryover bugs are plausible.
- Many “dummy_vars” scratch fields indicate the original VBA spreadsheet/model lineage; readability and auditability are poor.
- Some divergence comments (`VBA_DELTA`, disabled multi-prefetch iteration) show behavior may intentionally differ from upstream/reference VBA.
- Mixed use of per-state arrays vs chosen-state flat fields makes regressions easy when adding new checks or moving computations.

Study notes:
- Read it as two layers: `dml32_ModeSupportAndSystemConfigurationFull()` does coarse state search; `DISPCLK...Calculation()` does detailed chosen-state timing/bandwidth/watermark derivation.
- The major decision axes are voltage state, ODM/MPC/DPP count, DSC/link feasibility, MALL usage mode, prefetch mode, and immediate flip support.
- When tracing a bug, follow one surface `k` through: byte/block sizes → swath/DET → VM/meta/PTE rows → urgent burst factors → prefetch schedule → flip/watermark outputs.
- `mode_support_configuration()` is the final gate: many upstream booleans may already explain why a mode is rejected without reading the whole file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.h`

Purpose: minimal public header for the DCN3.2 VBA implementation. It exposes the two entrypoints and defines tuning/debug macros used by the `.c` file.

Important symbols/configuration:
- `dml32_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- `dml32_recalculate(struct display_mode_lib *mode_lib);`
- Debug/behavior toggles:
  - `__DML_VBA_DEBUG__` enables verbose tracing.
  - `__DML_VBA_ALLOW_DELTA__` gates behavior that intentionally differs from the original VBA model.
- Model constants:
  - `__DML_VBA_MIN_VSTARTUP__` starting point for prefetch/vstartup search.
  - `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`, `__DML_MAX_VRATIO_PRE__`, `__DML_MAX_BW_RATIO_PRE__`, `__DML_VBA_MAX_DST_Y_PRE__`.
  - Memory/clock thresholds: `MEM_STROBE_FREQ_MHZ`, `DCFCLK_FREQ_EXTRA_PREFETCH_REQ_MHZ`, `MEM_STROBE_MAX_DELIVERY_TIME_US`.
  - Sentinel BPP values: `BPP_INVALID`, `BPP_BLENDED_PIPE`.

Dependencies:
- Includes `../display_mode_enums.h` for display/DML enum types.
- Forward-declares `struct display_mode_lib`; the concrete layout is defined elsewhere.

Integration role:
- Serves as the narrow API boundary for this DCN3.2 validation module.
- Macros here directly shape search bounds and threshold behavior in the implementation, so they are effectively part of the algorithm contract.

Risks:
- These constants are “magic numbers” with sparse explanation; changing them shifts scheduling/acceptance behavior globally.
- Compile-time debug/delta switches can change observability or semantics without any runtime trace in the API.

Study notes:
- Treat this header as the file that names the public entrypoints and the key algorithm knobs.
- The most important constants to understand alongside the `.c` file are `__DML_VBA_MIN_VSTARTUP__`, `__DML_MAX_VRATIO_PRE__`, and the strobe/DCFCLK thresholds, because they directly affect prefetch feasibility logic.
