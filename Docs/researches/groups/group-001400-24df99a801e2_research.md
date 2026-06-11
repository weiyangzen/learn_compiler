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

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.h`

- Purpose: minimal public interface for the DCN20v2 VBA implementation.
- Exported API:
  - `dml20v2_recalculate(struct display_mode_lib *mode_lib);`
  - `dml20v2_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
- Dependencies:
  - Relies on the caller already knowing `struct display_mode_lib`; this header does not include the defining header itself.
- Integration role:
  - Separates the large calculation engine from callers in the DML/display pipeline code. One entry point appears intended for incremental recomputation, the other for full mode-support validation/system configuration.
- Risks/study notes:
  - The header is intentionally tiny; understanding semantics requires the `.c` implementation and the shared `display_mode_lib` data model.
  - Because there are only function declarations, ABI surface is small, but both APIs are stateful and mutate the passed `mode_lib`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.c`

- Purpose: derives DCN2.0 requestor (`RQ`), deadline generator (`DLG`), and TTU register-facing parameters from pipe/source/timing/scaler data. It converts high-level surface/timing descriptions into register-sized values and bounds.
- Main flow:
  - `dml20_rq_dlg_get_rq_reg()` builds `display_rq_params_st` from source parameters, then translates it into `display_rq_regs_st`.
  - `dml20_rq_dlg_get_dlg_reg()` collects system watermarks/latencies via `get_*` helpers, recomputes RQ parameters for the pipe, and fills `display_dlg_regs_st` and `display_ttu_regs_st`.
- Important helpers:
  - Format/surface characterization: `get_bytes_per_element`, `is_dual_plane`, `get_blk_size_bytes`.
  - Request sizing extraction: `extract_rq_sizing_regs`, `extract_rq_regs`.
  - DET split/swath handling: `handle_det_buf_split`.
  - Metadata/PTE geometry: `get_meta_and_pte_attr`; this is the densest helper, computing swath widths, meta row/chunk sizes, DPTE row/group sizing, and per-frame MPTE bounds from viewport, pitch, tiling, page size, and macro-tile geometry.
  - Timing-to-refclk conversion: `get_refcyc_per_delivery`, `calculate_ttu_cursor`.
  - Pipe DLG/TTU assembly: `dml20_rq_dlg_get_dlg_params`.
- Dependencies:
  - Includes `display_mode_lib.h`, `display_mode_vba.h`, `display_rq_dlg_calc_20.h`, and `dml_inline_defs.h`.
  - Consumes many external DML accessors not defined here: `Calculate256BBlockSizes`, `get_tcalc`, `get_min_ttu_vblank`, `get_dst_x_after_scaler`, `get_dst_y_prefetch`, `get_vratio_prefetch_l/c`, watermark getters, DSC delay getter, and debug printers like `print__rq_params_st`.
  - Uses `mode_lib->ip` and `mode_lib->soc` configuration values for buffer sizes, latency constants, page size, and clocking.
- Integration role:
  - Bridges analytical results and hardware programming. The prior VBA calculations establish watermarks/timing feasibility; this file packages them into register-shaped fields such as `refcyc_per_*`, `dst_y_per_*`, swath heights, chunk sizes, and DET plane split addresses.
  - Strongly tied to per-pipe register programming for luma/chroma/cursor fetch and TTU QoS.
- Risks and sharp edges:
  - Many register encodings are direct log2/scaled/fixed-point conversions; off-by-one or wrong-unit errors would silently program invalid hardware values.
  - Assertions assume bound satisfaction (`< 2^13`, `< 2^17`, etc.); invalid upstream parameters can trip these late.
  - Several hardware assumptions are hard-coded: 8KB chunk, 2KB meta chunk, cursor request sizing, special handling for tiny `htotal`, DCC/chroma limitations, and specific tile/page-shape cases.
  - Vertical-access and YUV420 cases branch heavily; those are likely the most fragile paths.
- Study notes:
  - Follow the data model in three layers: source surface geometry -> request/meta/PTE sizing -> DLG/TTU fixed-point register fields.
  - `get_meta_and_pte_attr()` is the best place to study how viewport/tiling/page geometry becomes request-group structure; `dml20_rq_dlg_get_dlg_params()` then maps higher-level timing results into actual programmable deadlines.
