# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c/chunk-e79c13a5ee43-00001-of-00002_research.md` |
| 2 | 262144-284091 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c/chunk-e79c13a5ee43-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e79c13a5ee43-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`

Partial-view note for chunk `00001-of-00002` only. This file is the DCN3.14 DML/VBA solver: it computes mode support, pipe topology, clocks, prefetch timing, VM/DCC overhead, watermarks, immediate-flip support, and stutter efficiency for AMD display pipelines. The top-level entrypoints visible here are `dml314_recalculate()` for the active chosen state and `dml314_ModeSupportAndSystemConfigurationFull()` for exhaustive per-state validation.

Important symbols and configuration:
- `Pipe`: local per-plane snapshot passed into timing helpers; bundles clocks, scaling ratios, format, scan mode, cursor count, DCC, ODM, and block geometry.
- Constants/macros: `DCN314_MAX_DSC_IMAGE_WIDTH`, `DCN314_MAX_FMT_420_BUFFER_WIDTH`, `__DML_VBA_MIN_VSTARTUP__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`; these strongly shape DSC limits, FMT buffering limits, vstartup search, reorder timing, and minimum deep-sleep DCFCLK.
- Core calculators:
  - DSC: `dscceComputeDelay()`, `dscComputeDelay()`
  - Prefetch: `CalculatePrefetchSchedule()`, `CalculatePrefetchSourceLines()`, `CalculateTWait()`
  - VM/DCC: `CalculateVMAndRowBytes()`, `CalculateDCCConfiguration()`, `CalculateRowBandwidth()`
  - Clocking: `RoundToDFSGranularityUp/Down()`, `CalculateDCFCLKDeepSleep()`, `dml314_CalculateWriteBackDISPCLK()`
  - Watermarks/stutter/flip: `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateFlipSchedule()`, `CalculateStutterEfficiency()`
  - Pipe geometry: `CalculateBytePerPixelAnd256BBlockSizes()`, `CalculateSwathWidth()`/`CalculateSwathAndDETConfiguration()` (the latter is cut off in this chunk).
- State carrier: almost everything writes into `mode_lib->vba` (`struct vba_vars_st`), using large per-plane/per-state arrays like `RequiredDPPCLK`, `PDEAndMetaPTEBytesPerFrame`, `PrefetchModePerState`, `ModeSupport`, `ValidationStatus`.

Dependencies and integration role:
- Depends on `dc.h`, `display_mode_lib.h`, `display_mode_vba_314.h`, and `dml_inline_defs.h` for enums, SOC/IP limits, helper math (`dml_min/max/ceil/floor/log2/round`), assertions, tracing, and the `display_mode_lib`/`vba` data model.
- Integrates as the hardware-derived policy engine for DRM/DC validation. It translates source timing/format/output choices into required DISPCLK/DPPCLK/DCFCLK, determines ODM/MPC split strategy, checks DSC/link feasibility, and produces watermarks/support flags used by higher-level mode validation and programming.
- The “full” path iterates all SOC states and MPC/ODM combinations, then selects `VoltageLevel`, `DPPPerPlane`, `DCFCLK`, `ReturnBW`, and `ImmediateFlipSupport` for the winning configuration.

Risks and sharp edges visible in this chunk:
- Extremely stateful: many helpers mutate shared `vba` arrays, so call ordering matters and refactors are risky.
- Heavy use of magic constants and hardware formulas with minimal abstraction; correctness is tied to undocumented hardware assumptions.
- Partial debug gating: many `dml_print()` calls are unconditional, not only under `__DML_VBA_DEBUG__`.
- Duplicate macro definitions for `BPP_INVALID` and `BPP_BLENDED_PIPE` appear twice.
- Multiple loops use `for (i = v->soc.num_states; i >= 0; i--)`; if backing arrays are sized to `num_states`, that pattern is worth checking carefully.
- Validation is multi-constraint and nonlocal: a small change in prefetch, VM sizing, or ODM policy can cascade into different selected clocks/state.
- The chunk ends mid-function (`CalculateSwathAndDETConfiguration`), so final swath/DET rules are incomplete here.

Study notes:
- Read this file as a pipeline of derived-state phases:
  1. format/block geometry
  2. swath/DET sizing
  3. DISPCLK/DPPCLK/DCFCLK/DSC delay
  4. VM/DCC row/meta accounting
  5. prefetch search over `VStartup`
  6. urgent bandwidth / immediate flip
  7. watermarks and stutter
  8. final mode-support decision
- `dml314_ModeSupportAndSystemConfigurationFull()` is the best map of the model; it shows which support checks gate `ModeSupport[i][j]` and how the chosen voltage/MPC state is selected.
- `CalculatePrefetchSchedule()` is the core timing feasibility solver; most later bandwidth/flip checks depend on its outputs.
- `CalculateVMAndRowBytes()` is the key bridge between surface layout/tiling and prefetch overhead; it is central for GPUVM/DCC-related failures.

### Chunk 2: `chunk-e79c13a5ee43-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`

This chunk is a bandwidth/latency sizing slice of the DCN3.14 display-mode model. It computes per-plane swath geometry and DET usage, derives extra/urgent latency terms, chooses a minimum `DCFCLK` per voltage state, and calculates unbounded-request/compressed-buffer behavior plus `MaxVStartup`. The code is heavily array-driven: each plane `k` is evaluated through format, scan direction, DPP count, ODM combine mode, viewport/surface dimensions, and VM/prefetch metadata.

Important symbols and configuration visible here:
- `CalculateSwathWidth(...)`: derives `SwathWidth{Y,C}`, `SwathWidthSingleDPP{Y,C}`, `MaximumSwathHeight{Y,C}`, and aligned UB widths `swath_width_{luma,chroma}_ub`. It branches on `SourceScan`, subsampled formats (`dm_420_*`), `ODMCombineEnabled`, `DPPPerPlane`, and `ForceSingleDPP`.
- The preceding DET-sizing block chooses min/max swath heights and splits `DETBufferSize{Y,C}` using hard thresholds such as half-buffer fit, `1.5x` Y/C ratio, 256-byte rounding for `dm_420_10`, and 64 KB DET granularity via `dml_ceil(..., 64)`.
- `CalculateExtraLatency(...)` and `CalculateExtraLatencyBytes(...)`: add round-trip latency plus return-bus delay, reordering bytes, chunk sizes, DCC meta traffic, and GPUVM/HostVM page-table overhead. Host VM depth is reduced as `HostVMMinPageSize` grows.
- `CalculateUrgentLatency(...)`: selects the max of three urgent-latency cases, with optional fabric-clock adjustment.
- `UseMinimumDCFCLK(...)`: core state-space evaluator over SoC states `i` and two sub-states `j`; combines average-bandwidth and peak-prefetch constraints, VM overhead, dynamic metadata timing, and startup limits to clamp `v->DCFCLKState[i][j]`.
- `CalculateUnboundedRequestAndCompressedBufferSize(...)` and `UnboundedRequest(...)`: enable unbounded requesting only for a single active DPP with no chroma, optionally restricted to eDP.
- `CalculateMaxVStartup(...)`: converts vblank budget to a capped startup line count, accounting for interlace and writeback delay.

Dependencies and integration role:
- Relies on DML helpers/macros: `dml_min/max/max3/floor/ceil/round`, `dml_print`, `__DML_ARB_TO_RET_DELAY__`, `noinline_for_stack`.
- Consumes many enums and shared model structures: `source_format_class`, `scan_direction_class`, `odm_combine_mode`, `output_encoder_class`, `unbounded_requesting_policy`, and `struct display_mode_lib::vba`.
- Calls into other timing/model helpers not shown here, notably `CalculateTWait(...)` and `CalculateVupdateAndDynamicMetadataParameters(...)`.
- The code is clearly downstream of earlier population of per-plane/per-state arrays and upstream of final display-mode support decisions such as viewport support and chosen DCFCLK state.

Risks and study notes:
- Rounding/alignment policy is critical and nontrivial: 64 KB DET rounding, 256-byte 4:2:0 10-bit swath rounding, 1024-byte floor, and repeated int/double conversions can shift boundary decisions.
- Several hardcoded heuristics deserve attention when validating behavior: `1.5` Y/C threshold, `15.75 * HTotal / PixelClock` in DPTE bandwidth, `1.05` guardband on final `DCFCLKState`.
- Array-index coupling is dense; correctness depends on every per-plane array sharing the same indexing and state dimensions.
- `UseMinimumDCFCLK(...)` mixes average-bandwidth and peak-prefetch models; if studying call flow, trace `PrefetchLines*`, `DPTEBytesPerRow`, `MetaRowBytes`, `MaximumVStartup`, and VM settings first.
- `CalculateUnboundedRequestAndCompressedBufferSize(...)` subtracts reserved DET from `ConfigReturnBufferSizeInKByte`; if caller inputs are inconsistent, resulting compressed buffer sizing could become marginal or invalid, so caller-side constraints matter.
