# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.c

Source group: `group-001408-b45fec895a29`
Grouped report: `Docs/researches/groups/group-001408-b45fec895a29_research.md`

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
