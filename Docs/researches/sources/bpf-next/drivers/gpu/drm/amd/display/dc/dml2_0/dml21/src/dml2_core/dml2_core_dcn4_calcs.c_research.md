# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c/chunk-e17b498cfb1a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c/chunk-e17b498cfb1a-00002-of-00003_research.md` |
| 3 | 524288-771917 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c/chunk-e17b498cfb1a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e17b498cfb1a-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c` (chunk 1/3)

**Purpose:** This chunk is the utility-heavy front half of the DCN4 DML2 calculation engine. It converts display plane/stream configuration plus SoC/QoS inputs into low-level scheduling and sizing terms: swath dimensions, DET/compressed-buffer allocation, VM/PTE/meta row costs, mcache/MALL usage, urgent/average bandwidth, ODM/DSC/link decisions, deep-sleep clocks, and prefetch timing inputs.

**Important symbols/configuration:**
- File-local constants set hardware/model assumptions: `DML2_MAX_FMT_420_BUFFER_WIDTH`, `DML_MAX_NUM_OF_SLICES_PER_DSC`, `DML_MAX_COMPRESSION_RATIO`, `DML_MAX_VSTARTUP_START`, `ALLOW_SDPIF_RATE_LIMIT_PRE_CSTATE`.
- String helpers `dml2_core_internal_bw_type_str` and `dml2_core_internal_soc_state_type_str` support verbose tracing.
- Macro-generated accessors (`dml_get_per_pipe_var_func`, `dml_get_per_plane_var_func`, `dml_get_var_func`) expose fields from the internal mode-lib state without duplicating boilerplate.
- Core helper families visible here:
  - Format/tiling geometry: `dml_is_420`, `dml_get_tile_block_size_bytes`, `dml_get_gfx_version`, `CalculateBytePerPixelAndBlockSizes`.
  - Pipe/plane mapping and phantom-pipe handling: `dml_calc_pipe_plane_mapping`, `dml_is_phantom_pipe`, `dml_get_is_phantom_pipe`.
  - Swath/DET sizing: `CalculateSwathWidth`, `UnboundedRequest`, `CalculateDETBufferSize`, `CalculateSwathAndDETConfiguration`.
  - VM/DCC/meta math: `CalculateHostVMDynamicLevels`, `CalculateVMAndRowBytes`, `CalculateDCCConfiguration`, `CalculateVMRowAndSwath`.
  - MALL/mcache/tdlut: `CalculateMALLUseForStaticScreen`, `CalculateSurfaceSizeInMall`, `calculate_mcache_row_bytes`, `calculate_mcache_setting`, `calculate_tdlut_setting`.
  - Bandwidth/QoS: `dml_get_return_bandwidth_available`, `calculate_bandwidth_available`, `calculate_avg_bandwidth_required`, `get_urgent_bandwidth_required`, `CalculateUrgentLatency`, `CalculateTripToMemory`, `CalculateMetaTripToMemory`, `CalculateExtraLatency`.
  - Output/link/ODM/DSC: `TruncToValidBPP`, `CalculateRequiredDispclk`, `DecideODMMode`, `ValidateODMMode`, `CalculateODMMode`, `CalculateOutputLink`, `RequiredDTBCLK`, `DSCDelayRequirement`, `dscceComputeDelay`, `dscComputeDelay`.
  - Prefetch/timing support: `CalculatePrefetchSourceLines`, `CalculateVUpdateAndDynamicMetadataParameters`, `CalculateTarb`, `CalculateTWait`, start of `CalculatePrefetchSchedule`.

**Dependencies:** The chunk depends on DML internal structs/enums from `dml2_internal_shared_types.h`, public/internal calc declarations from `dml2_core_dcn4_calcs.h`, logging/assertion macros from `dml2_debug.h`, and float helpers like `math_ceil2`, `math_floor2`, `math_round`, `math_log`, `math_min/max*` from `lib_float_math.h`. Inputs are dominated by `dml2_display_cfg`, plane/stream descriptors, SoC QoS tables, and scratch/local structs used to avoid stack blowups.

**Integration role:** This is not policy/UI code; it is the numeric core the AMD display driver uses to decide whether a mode is supportable and how to program buffers/clocks/pipe topology. Many helpers feed later support bits such as `ViewportSizeSupport`, `PTEBufferSizeNotExceeded`, `DCCMetaBufferSizeNotExceeded`, `ExceededMALLSize`, urgent/average BW checks, DSC/FEC requirements, and prefetch feasibility.

**Risks:**
- Many paths hard-assert on unsupported enum combinations (`DML_ASSERT(0)`), so format/swizzle/page-size expansion is brittle.
- Heavy float math plus repeated ceil/floor/round conversions makes off-by-one and threshold behavior important, especially for DET splits, swath widths, DSC delay, VM row widths, and link BPP truncation.
- Phantom-pipe, HostVM, one-row-per-frame, iMALL, and forced-override paths materially change resource accounting; regressions are likely if these modes are touched without full coverage.
- Some comments explicitly flag gaps or model drift (`FIXME_STAGE2`, `FIXME_DCN4`, “VBA_DELTA”), so this code is partly hand-aligned against older VBA logic rather than purely derived.
- `CalculatePrefetchSchedule` is only partially visible in this chunk, so downstream use of the computed timing terms is incomplete here.

**Study notes:**
- Read this file as a pipeline: format/tiling geometry -> swath/DET -> VM/meta rows -> bandwidth/latency -> ODM/link/DSC -> prefetch schedule.
- The most central data structures in this chunk are the per-plane/per-pipe arrays carried through scratch params; following `k`-indexed arrays is more useful than reading helpers in isolation.
- For debugging real mode-support failures, `dml2_print_mode_support_info` and the pervasive `DML_LOG_VERBOSE` calls are first-class instrumentation, not noise.
- If continuing into later chunks, focus on callers that assemble `myPipe[]`, `mode_lib->mp`, and final `support` bits, because this chunk mostly defines the computational primitives those higher-level passes consume.

### Chunk 2: `chunk-e17b498cfb1a-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`

This chunk is the DCN4 mode-support and scheduling core for AMD display pipes. The visible code finishes `CalculatePrefetchSchedule()`, then builds the higher-level pipeline that decides whether a display configuration is supportable at a given clock/pstate: prefetch timing, urgent/average bandwidth, immediate flip, watermarks, MALL/SubVP policy, buffer sizing, output-link constraints, and final `ModeSupport`.

Important symbols and flow:
- `CalculatePrefetchSchedule(...)` is the per-plane prefetch scheduler. In this tail it derives `Tvm/Tr0/Tpre`, chooses between one-time-only (`oto`) and equalized (`equ`) schedules, computes `dst_y_prefetch`, `VRatioPrefetchY/C`, prefetch VM/row/pixel bandwidths, and hard-fails via `NoTimeToPrefetch` when line-budget or bandwidth constraints collapse.
- Global prefetch interaction is checked by `CheckGlobalPrefetchAdmissibility(...)`, which estimates detile-buffer refill interference across planes using ROB/compression-buffer occupancy and can request a prefetch-schedule recompute through `recalc_prefetch_schedule`.
- Bandwidth aggregation is centralized in `calculate_peak_bandwidth_required(...)`, which repeatedly calls `get_urgent_bandwidth_required(...)` to produce urgent/non-urgent, vactive-only, and quality-row variants for each SoC state and bandwidth target (`sdp`/`dram`).
- Immediate-flip support is split into budget discovery and per-pipe scheduling: `get_bandwidth_available_for_immediate_flip()`, `calculate_immediate_flip_bandwidth_support()`, and `CalculateFlipSchedule(...)`. The flip path mirrors prefetch logic with VM and row-trip timing, register-field ceilings (`dst_y_per_vm_flip < 32`, `dst_y_per_row_flip < 16`), and optional lower-bound bandwidth mode (`use_lb_flip_bw`).
- Watermark and pstate logic is handled by `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport(...)`, which computes urgent, retraining, DRAM/FCLK change, stutter, Z8, and G6 temp-read blackout watermarks, then checks whether latency can be hidden in vactive/vblank or requires explicit pstate strategies.
- `dml_core_ms_prefetch_check(...)` is the orchestration layer for mode-support prefetch analysis. It computes host-VM inefficiency, 3DLUT/TDLUT overheads, extra latency, per-plane prefetch schedules, urgent burst factors, urgent bandwidth support, optional global-prefetch re-evaluation, immediate-flip schedules, and watermarks.
- `dml_core_mode_support(...)` is the top-level evaluator. It initializes the working state, derives clock/domain indices, validates scaler/output/link/DSC/pipe topology constraints, computes swath/DET/VM/meta geometry, available bandwidth, latency hiding, prefetch feasibility, ROB/outstanding-request sufficiency, and finally sets `mode_lib->ms.support.ModeSupport`.

Dependencies visible in the chunk:
- Heavy use of DML math/util helpers and predicates: `math_ceil2`, `math_floor2`, `math_min2`, `math_max2`, `math_max3`, `dml_is_420`, `dml_is_vertical_rotation`, `dml_is_phantom_pipe`, `DML_ASSERT`, `DML_LOG_VERBOSE`.
- Relies on many external calculators not shown here, including `CalculateExtraLatency`, `CalculateVMRowAndSwath`, `CalculateSwathAndDETConfiguration`, `CalculateOutputLink`, `CalculateODMMode`, `CalculateUrgentBurstFactor`, `calculate_bandwidth_available`, `calculate_avg_bandwidth_required`, `calculate_tdlut_setting`, and `get_urgent_bandwidth_required`.
- Configuration comes from nested SoC/IP/display descriptors: `display_cfg`, `mode_lib->soc`, `mode_lib->ip`, `mode_lib->ms`, plus per-plane overrides such as `uclk_pstate_change_strategy`, DSC slice overrides, MALL/SubVP knobs, reserved vblank, and immediate-flip enable.

Integration role:
- This file is the policy engine that turns plane/stream/timing/surface descriptions into a supported-or-not verdict plus programming-facing side products: DPP/ODM selection, output link parameters, prefetch lines, watermarks, flip budgets, and latency margins.
- The chunk is ABI/tooling relevant because many outputs are register-constrained quantities rounded to quarter-line or integer-line granularities, and because support decisions are sensitive to table-driven SoC QoS data such as per-UCLK latency entries and blackout tables.

Risks and sharp edges:
- The logic is extremely stateful and cross-coupled; small changes to rounding, register caps, or “max of latency vs bandwidth” formulas can silently flip `ModeSupport`.
- Several checks depend on quarter-line rounding and manual guard bands (`31 * LineTime`, `15 * LineTime`, `63.75`, flip line caps). These are easy regression points when porting or refactoring.
- Global prefetch admissibility mutates scheduling inputs (`impacted_dst_y_pre`, `recalc_prefetch_schedule`) and loops until stable; this is a likely source of mode-support mismatches between analysis stages.
- There are many override escape hatches in `display_cfg->...overrides`; behavior can diverge substantially from nominal formulas, especially for MALL/SubVP, DSC slices, reserved vblank, and pstate strategy.
- `find_max_impact_plane()` falls back to `this_plane_idx` when `max_idx <= 0`; because index `0` is treated as a fallback case, this deserves scrutiny if plane 0 should legitimately be the max-impact peer.
- The chunk mixes pure calculations with policy assertions and debug-only diagnostics; understanding failures requires tracking both hard returns and “support” bitfields.

Study notes:
- Read this file as a staged pipeline: geometry/buffer derivation -> latency/bandwidth modeling -> prefetch/flip scheduling -> watermark/pstate evaluation -> final boolean gate.
- The most important data products to trace across the chunk are `dst_y_prefetch`, `RequiredPrefetchBWMax`, `prefetch_vmrow_bw`, `final_flip_bw`, urgent/non-urgent bandwidth matrices, and the various `support.*` flags.
- DCN4-specific behavior in this chunk is especially visible in QoS/UCLK handling, G6 temp-read blackout lookup, MALL/SubVP policy checks, and the dual SoC-state bandwidth evaluation (`sys_active` vs `svp_prefetch`).

### Chunk 3: `chunk-e17b498cfb1a-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c` (chunk 3/3, partial)

**Purpose**
This chunk is the back half of DCN4 display-mode programming. It takes previously derived per-plane/per-stream geometry and bandwidth inputs, computes detailed timing/buffer metrics, then materializes hardware-facing register/programming outputs plus “informative” diagnostics.

**Important symbols and configuration**
- `CalculatePixelDeliveryTimes(...)` finalizes per-plane luma/chroma pipeline delivery and per-request delivery times for active and prefetch phases. It switches formulas based on vertical scaling ratio and whether chroma exists.
- `CalculateMetaAndPTETimes(...)` computes nominal/vblank/flip timing for:
  - DCC meta chunks
  - GPUVM/PTE groups
  - TDLUT groups
  It is gated by `surface.dcc.enable`, `gpuvm_enable`, `mrq_present`, rotation, and `setup_for_tdlut`.
- `CalculateVMGroupAndRequestTimes(...)` derives VM group/request service times during vblank and flip from VM byte counts, page-table levels, DCC meta-PTE traffic, and optional TDLUT traffic.
- `CalculateStutterEfficiency(...)` estimates compressed-buffer effectiveness, DET-backed stutter period, burst time, stutter efficiency, Z8 efficiency, and `DCHUBBUB_ARB_CSTATE_MAX_CAP_MODE`.
- `dml_core_mode_programming(...)` is the main orchestrator:
  - zeroes scratch/program state
  - imports clocks from `programming`/`min_clk_table`
  - computes byte-per-pixel, swaths, DET, MALL/MCACHE, VM rows, urgent latency, prefetch schedule, flip schedule, watermarks, TTU/DLG timing, stutter metrics
  - populates `mode_lib->mp` as the central results store
  - returns `PrefetchAndImmediateFlipSupported`
- `dml2_core_calcs_mode_programming_ex(...)` is the public wrapper.
- `dml2_core_calcs_get_dpte_row_height(...)` is a focused helper that reuses `CalculateVMAndRowBytes(...)` to expose only DPTE row height.
- Register emitters:
  - `rq_dlg_get_wm_regs(...)`
  - `rq_dlg_get_rq_reg(...)`
  - `rq_dlg_get_dlg_reg(...)`
  - `rq_dlg_get_arb_params(...)`
  These translate `mode_lib->mp` results into DCHUB/DLG/TTU/ARB register fields.
- Public getters expose results to callers:
  - watermarks, arb params, per-pipe regs
  - global sync / stream programming
  - FAMS2 global/stream programming
  - MCACHE/MALL allocation
  - plane/stream support info
  - large “informative” summary block

**Dependencies visible in this chunk**
- Core inputs: `dml2_display_cfg`, `core_display_cfg_support_info`, `dml2_core_internal_display_mode_lib`, `dml2_display_cfg_programming`, `dml2_mcg_min_clock_table`.
- Heavy reliance on `mode_lib->scratch`, `mode_lib->mp`, `mode_lib->soc`, `mode_lib->ip`, `mode_lib->ip_caps`.
- Helper families used but defined elsewhere:
  - geometry/bandwidth calculators: `Calculate*`, `calculate_*`
  - accessors: many `dml_get_*`
  - math/util: `math_ceil2`, `math_floor2`, `math_max2`, `math_min2`, `math_pow`, `math_log2_approx`
  - topology/format helpers: `dml_is_vertical_rotation`, `dml_is_phantom_pipe`, `uclk_khz_to_dram_bw_mbps`
- Debug/validation infrastructure:
  - `DML_LOG_VERBOSE`
  - `DML_ASSERT`
  - feature guards like `__DML_VBA_DEBUG__`, `__DML_VBA_ALLOW_DELTA__`

**Integration role**
This code is the bridge between abstract mode feasibility calculations and actual programming artifacts:
- It consumes already-selected clocks/support decisions.
- It computes schedule-sensitive runtime quantities: prefetch windows, VM/meta timing, urgent bandwidth, flip support, watermarks, stutter behavior.
- It then emits:
  - per-pipe RQ/DLG/TTU/DET programming
  - watermark/arb programming
  - FAMS2 stream/global programming
  - support and telemetry-style “informative” outputs

**Risks and edge cases visible here**
- Many divisions assume nonzero clocks, throughput, request counts, and buffer-derived denominators; some are guarded by asserts, some are not.
- `CalculateVMGroupAndRequestTimes(...)` accumulates `num_group_per_lower_vm_stage` and `num_req_per_lower_vm_stage` outside the per-surface loop; as written, later surfaces inherit prior totals. That may be intentional aggregate modeling, but it is easy to misread as a per-surface bug.
- Several fields for chroma/plane1 use `plane1.y_start` for both X and Y assignments in visible code paths; if intentional it needs context, otherwise it is suspicious.
- Register packing relies on fixed-point scaling and explicit clamps/asserts; overflow behavior is partly assert-based and partly saturating.
- Scratch reuse is dense. Correctness depends on full initialization order inside `dml_core_mode_programming(...)`.

**Study notes**
- Read `dml_core_mode_programming(...)` as the control spine; almost every later getter is just formatting data already stored in `mode_lib->mp`.
- `mode_lib->mp` is the canonical intermediate/result structure for this file.
- There are three major output layers in this chunk:
  1. scheduling/bandwidth metrics (`TimePer*`, `VStartup`, `MinTTUVBlank`, stutter)
  2. hardware register views (`rq/dlg/ttu/arb/wm`)
  3. exported diagnostics (`informative`, support info, FAMS2 metadata)
- For understanding register fields, trace:
  `Calculate* timings -> mode_lib->mp fields -> rq_dlg_get_* -> public getters`.
