# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.c

Source group: `group-001400-24df99a801e2`
Grouped report: `Docs/researches/groups/group-001400-24df99a801e2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.c`

- Purpose: DCN2.0/v2 display mode validation and bandwidth analysis core. It computes mode support, clock selections, swath/DET sizing, prefetch timing, urgent/stutter/DRAM-change watermarks, DSC delays, immediate-flip support, and final per-plane/global values stored in `mode_lib->vba`.
- Key entry points:
  - `dml20v2_recalculate()` runs `ModeSupportAndSystemConfiguration`, derives `FabricAndDRAMBandwidth`, adjusts interlace pixel clocks, then executes pipe configuration plus watermark/performance calculation.
  - `dml20v2_ModeSupportAndSystemConfigurationFull()` is the full validator over SoC states and MPC/ODM combinations; it sets `VoltageLevel`, `DPPPerPlane`, `DISPCLK`, `DCFCLK`, `ReturnBW`, `ODMCombineEnabled`, `DSCEnabled`, and `OutputBpp`.
- Important internal helpers:
  - Bandwidth/latency: `adjust_ReturnBW`, `CalculateTWait`, `CalculateActiveRowBandwidth`, `CalculateFlipSchedule`, `CalculateRemoteSurfaceFlipDelay`.
  - Prefetch path: `CalculateDelayAfterScaler`, `CalculatePrefetchSchedule`, `CalculatePrefetchSourceLines`, `CalculateVMAndRowBytes`.
  - Clock quantization: `RoundToDFSGranularityUp/Down`.
  - Compression/output: `dscceComputeDelay`, `dscComputeDelay`, `TruncToValidBPP`.
  - Pipe sizing: `dml20v2_DisplayPipeConfiguration`.
- Configuration/data dependencies:
  - Heavy dependence on `struct display_mode_lib` and especially `mode_lib->vba` arrays/scalars for all plane and SoC-state inputs/outputs.
  - Uses enums and helpers from `display_mode_lib.h` and `dml_inline_defs.h`: `dml_min/max/ceil/floor/log2/pow/round`, `ASSERT`, `DTRACE`, `dml_print`, tiling/output/source format enums, validation status enums.
  - Calls visible-but-external routines such as `ModeSupportAndSystemConfiguration`, `PixelClockAdjustmentForProgressiveToInterlaceUnit`, `Calculate256BBlockSizes`, `CalculateWriteBackDISPCLK`, `CalculateMinAndMaxPrefetchMode`.
- Integration role:
  - This is the numeric “truth source” for DCN20 mode feasibility. Later code can consume finalized `vba` state for register programming, watermark setup, pipe splitting, DSC/ODM decisions, and runtime support reporting.
  - The file also duplicates some logic in two layers: a fast recalc path and a full per-state validation path.
- Risks and sharp edges:
  - Extremely stateful and mutation-heavy; almost every helper writes into `mode_lib->vba`, so call ordering matters.
  - Many formulas use magic constants and hardware-derived thresholds; correctness depends on preserving exact arithmetic and units.
  - Mixed use of `bool`, integers, doubles, and enum-as-integer comparisons makes silent truncation/rounding risk real.
  - Several comments flag uncertainty or oddity, e.g. “Let’s do this calculation again??”, TODOs around DSC delay and remote surface flip formula, and “HW gospel” warning not to restyle casually.
  - Large nested loops over planes/states/MPC modes make it hard to isolate regressions; blended-pipe propagation and ODM/DSC interactions are especially easy to misread.
- Study notes:
  - Read in layers: `ModeSupportAndSystemConfigurationFull()` first for capability selection, then `dml20v2_DisplayPipeConfiguration()` for swath/DET sizing, then `...PrefetchParametersWatermarksAndPerformanceCalculation()` for runtime timing/watermarks.
  - Track a few central derived values through the file: `ReturnBW`, `SwathWidthY`, `BytePerPixelDET*`, `Prefetch*`, `UrgentWatermark`, `DRAMClockChangeSupport`, `ImmediateFlipSupported`.
