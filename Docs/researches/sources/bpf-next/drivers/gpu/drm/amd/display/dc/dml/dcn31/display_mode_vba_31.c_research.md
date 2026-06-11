# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c/chunk-7d516cd17965-00001-of-00002_research.md` |
| 2 | 262144-281777 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c/chunk-7d516cd17965-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7d516cd17965-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`

- Purpose: DCN3.1 display-mode math engine. This chunk implements the main recalculation flow for mode support, per-plane pipe configuration, DISPCLK/DPPCLK/DCFCLK selection, DSC delay, VM/PTE/meta fetch sizing, prefetch scheduling, urgent/watermark calculations, immediate-flip feasibility, DCC setup, and stutter efficiency. The file explicitly says it is hardware-authored “gospel” and should stay close to source behavior.

- Important symbols/configuration:
  - `Pipe`: compact per-pipe snapshot passed into scheduling helpers instead of using the full global state.
  - Macros: `DCN31_MAX_DSC_IMAGE_WIDTH`, `DCN31_MAX_FMT_420_BUFFER_WIDTH`, `DCN3_15_MIN_COMPBUF_SIZE_KB`, `DCN3_15_MAX_DET_SIZE`, `__DML_VBA_MIN_VSTARTUP__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`.
  - Entry points in this chunk:
    - `dml31_recalculate()`: top-level runtime recompute sequence.
    - `dml31_ModeSupportAndSystemConfigurationFull()`: full multi-state mode-support search/selection.
    - `DisplayPipeConfiguration()`: derives swath/DET layout.
    - `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`: main post-selection bandwidth/prefetch/watermark pass.
  - DSC helpers: `dscceComputeDelay()`, `dscComputeDelay()`.
  - Scheduling/bandwidth helpers: `CalculatePrefetchSchedule()`, `CalculateVMAndRowBytes()`, `CalculateFlipSchedule()`, `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateDCFCLKDeepSleep()`, `CalculateUrgentBurstFactor()`, `CalculatePixelDeliveryTimes()`, `CalculateMetaAndPTETimes()`, `CalculateVMGroupAndRequestTimes()`, `CalculateStutterEfficiency()`.
  - Link/BPP logic: `TruncToValidBPP()` decides legal output BPP under HDMI/DP/DP2.0/DSC constraints.
  - DCN3.15-specific behavior appears in `PatchDETBufferSizeInKByte()` and DET override checks.

- Dependencies:
  - Headers: `dc.h`, `display_mode_lib.h`, `dcn30/display_mode_vba_30.h`, `display_mode_vba_31.h`, `dml_inline_defs.h`.
  - Heavy reliance on `struct display_mode_lib` and `mode_lib->vba` (`struct vba_vars_st`) as the shared mutable state store.
  - Reuses prior-generation helpers such as `dml30_CalculateBytePerPixelAnd256BBlockSizes()`.
  - Uses many DML math wrappers (`dml_min/max/floor/ceil/log2/round`) and DC/DML enums (`source_format_class`, `output_format_class`, `odm_combine_mode`, `scan_direction_class`, etc.).
  - Integrates with higher-level mode validation through externally defined `ModeSupportAndSystemConfiguration()` and `PixelClockAdjustmentForProgressiveToInterlaceUnit()`.

- Integration role:
  - This file is the decision core that converts display topology + format/scaling/link parameters into:
    - chosen voltage state and clock plan,
    - ODM/MPC/DPP split decisions,
    - mode-support booleans,
    - prefetch/flip support,
    - watermarks and deep-sleep/stutter metrics.
  - The code stores both candidate-state results (`[state][mpc][plane]`) and the final selected operating point in `vba`.

- Risks:
  - Extremely stateful: most helpers mutate large shared `vba` arrays; correctness depends on call order.
  - Floating-point-heavy with extensive `ceil/floor` and quarter-line rounding; off-by-one timing regressions are plausible.
  - Many magic constants and hardware thresholds are baked in.
  - Error semantics are inverted in places: `CalculatePrefetchSchedule()` returns `true` on error.
  - Some logging is unconditional via `dml_print()`, not only under `__DML_VBA_DEBUG__`.
  - Duplicate macro definitions for `BPP_INVALID`/`BPP_BLENDED_PIPE` appear near the top.
  - This chunk ends mid-`CalculateSwathAndDETConfiguration()`, so final swath/DET selection logic is incomplete here.

- Study notes:
  - Start with `dml31_recalculate()` for the runtime flow, then `dml31_ModeSupportAndSystemConfigurationFull()` for the exhaustive state search.
  - Track these axes carefully: per-plane, per-timing (`BlendingAndTiming`), per-SOC-state, and MPC/ODM combination mode.
  - Key conceptual pipeline:
    1. derive byte/block geometry,
    2. derive swath/DET layout,
    3. compute required clocks,
    4. size VM/meta/PTE traffic,
    5. solve prefetch schedule,
    6. validate bandwidth/flip/watermarks,
    7. choose supported state.
  - If revisiting bugs, inspect `CalculatePrefetchSchedule()`, `CalculateVMAndRowBytes()`, `CalculateFlipSchedule()`, and `TruncToValidBPP()` first; they contain most of the policy and threshold decisions visible in this chunk.

### Chunk 2: `chunk-7d516cd17965-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c` (chunk 2/2)

**Purpose**  
This chunk contains DCN3.1 display-mode helper logic for per-plane swath sizing, DET buffer partitioning, latency modeling, minimum `DCFCLK` selection, and compressed-buffer / unbounded-request decisions. It is clearly part of the DML validation pipeline that turns plane/timing/VM settings into feasibility checks and clock requirements.

**Important symbols and configuration**
- `CalculateSwathWidth(...)`
  - Derives per-plane luma/chroma swath widths from viewport dimensions, scan direction, ODM combine mode, and DPP split.
  - Handles 4:2:0 formats by halving chroma swath width.
  - Produces `MaximumSwathHeight*` and `swath_width_*_ub` aligned to 256-byte block geometry.
  - `ForceSingleDPP` overrides split behavior.
- DET sizing / viewport support fragment above `CalculateSwathWidth`
  - Chooses luma/chroma swath heights and DET partition (`DETBufferSizeY/C`) using rounded swath sizes and a `1.5` luma-to-chroma threshold.
  - Marks `ViewportSizeSupport` / `ViewportSizeSupportPerPlane[k]` false when minimum swaths cannot fit or exceed max swath widths.
- `CalculateExtraLatency(...)`
  - Converts extra latency bytes into time using `DCFCLK` and `ReturnBW`, adding `RoundTripPingLatencyCycles` and `__DML_ARB_TO_RET_DELAY__`.
- `CalculateExtraLatencyBytes(...)`
  - Models buffering overhead from reordering, pixel/meta chunks, and GPUVM/HostVM page-table traffic.
  - Host VM depth is reduced for larger page sizes.
- `CalculateUrgentLatency(...)`
  - Takes the max of three urgent-latency modes, then optionally adjusts by fabric clock ratio.
- `UseMinimumDCFCLK(...)`
  - Core state-selection routine.
  - Iterates voltage states and two sub-states, computes average-bandwidth and peak-prefetch `DCFCLK` requirements, then caps state result to `v->DCFCLKPerState[i]`.
  - Integrates VM overhead, urgent latency, prefetch windows, metadata timing, and DPTE bandwidth.
- `CalculateUnboundedRequestAndCompressedBufferSize(...)`
  - Computes whether unbounded request mode is enabled and derives compressed-buffer size from return-buffer budget minus DET reservations.
- `UnboundedRequest(...)`
  - Enables only for single-DPP, no-chroma cases, optionally restricted to eDP output.

**Dependencies visible in this chunk**
- DML math helpers: `dml_ceil`, `dml_floor`, `dml_round`, `dml_min`, `dml_max`, `dml_max3`.
- External helpers: `CalculateTWait(...)`, `CalculateVupdateAndDynamicMetadataParameters(...)`.
- Shared state/types:
  - `struct display_mode_lib`, `struct vba_vars_st`
  - enums `source_format_class`, `scan_direction_class`, `odm_combine_mode`, `unbounded_requesting_policy`, `output_encoder_class`
- Constants/macros:
  - `__DML_ARB_TO_RET_DELAY__`
  - `DC__VOLTAGE_STATES`, `DC__NUM_DPP__MAX`
  - `__DML_VBA_DEBUG__` gated tracing

**Integration role**
- These are internal static helpers; they do not appear to own policy by themselves, but they feed the larger mode-validation / clock-selection flow.
- `UseMinimumDCFCLK` is the integration center in this chunk: it consumes many arrays already prepared elsewhere (`PrefetchLines*`, `DPTEBytesPerRow`, `MetaRowBytes`, `UrgLatency`, `ProjectedDCFCLKDeepSleep`, etc.) and writes back `v->DCFCLKState[i][j]`.
- The swath-width and DET-buffer logic provides the geometry and memory-footprint constraints that upstream feasibility checks and downstream bandwidth math depend on.

**Risks and edge cases**
- Heavy unit coupling: bytes, KB, cycles, clocks, pixels, lines, and time are mixed throughout; a caller-side unit mistake would silently skew results.
- Many threshold constants are embedded inline (`1.5`, `64`, `1024`, `2/3`, `15.75`, `1.05`), which makes audit and porting harder.
- Integer/double mixing is frequent; rounding boundaries are important for feasibility and may create off-by-one behavior near swath/block limits.
- `UseMinimumDCFCLK` divides by `NoOfDPPState[k]` and uses many per-plane denominators/timing windows without local guards; correctness depends on caller/setup invariants.
- `UnboundedRequest(...)` keys off `Output[0]` and single-plane assumptions; this is compact but easy to misuse if multi-output policy changes.

**Study notes**
- Read this chunk as three layers:
  1. Geometry/alignment: swath widths/heights, max heights, DET partitioning.
  2. Latency modeling: extra latency bytes/time, urgent latency adjustment.
  3. Clock closure: `UseMinimumDCFCLK` combines bandwidth, VM, prefetch, and metadata into per-state `DCFCLK`.
- The most important function to trace is `UseMinimumDCFCLK(...)`; everything else here either feeds it directly or encodes adjacent buffer-policy decisions.
- Debug builds are helpful: `__DML_VBA_DEBUG__` prints many intermediate values that correspond closely to the model’s internal equations.
