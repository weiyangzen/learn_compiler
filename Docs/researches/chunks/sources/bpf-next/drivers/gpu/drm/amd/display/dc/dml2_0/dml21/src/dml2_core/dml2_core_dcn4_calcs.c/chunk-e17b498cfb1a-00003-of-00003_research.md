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
