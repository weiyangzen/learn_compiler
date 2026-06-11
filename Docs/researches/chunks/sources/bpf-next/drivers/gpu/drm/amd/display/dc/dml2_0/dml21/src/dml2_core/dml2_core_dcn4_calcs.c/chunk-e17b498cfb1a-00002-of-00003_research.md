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
