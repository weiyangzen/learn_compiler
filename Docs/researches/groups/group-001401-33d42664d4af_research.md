## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.h`

Purpose: public DCN2.0 interface for converting display pipe descriptions into hardware-facing RQ, DLG, and TTU register structs. This header is declaration-only; it exposes the calculation entry points without showing implementation details.

Important symbols/configuration: `dml20_rq_dlg_get_rq_reg()` fills `display_rq_regs_st` from one `display_pipe_params_st`. `dml20_rq_dlg_get_dlg_reg()` fills `display_dlg_regs_st` and `display_ttu_regs_st` from an `display_e2e_pipe_params_st` array plus policy toggles `cstate_en`, `pstate_en`, `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`. The forward-declared `struct display_mode_lib` is the central context object.

Dependencies: includes `../display_rq_dlg_helpers.h`, so all register/pipe parameter types come from the shared helper layer rather than this header. The API shape implies tight coupling to AMD DML type definitions and register packing conventions.

Integration role: this is a narrow contract layer between higher-level mode validation / pipe setup code and the DCN2 register programming path. The boolean knobs suggest the caller can request alternate timing assumptions without changing pipe descriptions.

Risks and study notes: because only prototypes are present, correctness depends entirely on out-of-line implementation and helper struct definitions. The API is hardware-specific and register-encoding-sensitive, so any signature drift or helper struct layout change would propagate widely.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.c`

Purpose: implementation of the DCN2 “v2” request-queue/deadline/TTU calculator. It derives swath sizing, metadata/PTE fetch geometry, detile-buffer splits, delivery timing, and finally encodes those into register structs consumed by display hardware programming.

Important symbols/configuration:
- Top-level entry points are `dml20v2_rq_dlg_get_rq_reg()` and `dml20v2_rq_dlg_get_dlg_reg()`.
- Core helpers:
  - `get_bytes_per_element()` and `is_dual_plane()` classify source formats.
  - `get_meta_and_pte_attr()` is the key geometry routine; it computes swath width, meta row/chunk sizing, DPTE row/group sizing, and per-row upper bounds from viewport, tiling, page size, pitches, and macro-tile shape.
  - `handle_det_buf_split()` partitions DET buffer between luma/chroma and may halve luma request width when capacity is tight.
  - `extract_rq_regs()` and `extract_rq_sizing_regs()` convert abstract sizing into register fields using log2 encodings.
  - `dml20v2_rq_dlg_get_dlg_params()` converts source/destination/scaler/clock/watermark state into DLG and TTU register values.
  - `calculate_ttu_cursor()` separately models cursor request cadence.
- Hard-coded policy values are prominent: `chunk_bytes = 8192`, `meta_chunk_bytes = 2048`, `min_meta_chunk_bytes = 256`, `mpte_group_bytes = 2048`, several fixed QoS values, and a special `htotal <= 75` fallback that forces large minimum vblank thresholds.
- Many register fields are encoded as scaled fixed-point or capped integers, often via `dml_pow(2, n)`, `dml_log2`, `dml_floor`, `dml_ceil`, and direct casts.

Dependencies: includes `display_mode_lib.h`, `display_mode_vba.h`, `display_rq_dlg_calc_20v2.h`, and `dml_inline_defs.h`. It relies heavily on `display_mode_lib` contents (`ip` and `soc` capability/latency tables), VBA helper functions such as `get_tcalc()`, `get_min_ttu_vblank()`, `get_dst_y_prefetch()`, `get_wm_*()`, `get_total_immediate_flip_*()`, and debug printers like `print__rq_regs_st()`. `Calculate256BBlockSizes()` is also external and central to block geometry.

Integration role: this file is the computational bridge between abstract display pipeline validation data and concrete per-pipe hardware programming values. It consumes end-to-end pipe descriptions, clocks, scaling ratios, cursor state, and platform capabilities, then emits register-ready structs for RQ/DLG/TTU blocks.

Risks:
- Very assertion-heavy; unsupported geometry or timing can trip `ASSERT` rather than degrade gracefully.
- Numeric behavior is sensitive to rounding, fixed-point scaling, and implicit truncation when casting `double` to integer register fields.
- Several comments admit hacks or TODOs, especially around ODM/MPC combine behavior, chroma/meta handling, and viewport/vblank assumptions.
- `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support` are explicitly ignored in `dml20v2_rq_dlg_get_dlg_reg()`, so the API surface is ahead of actual behavior.
- The file warns it is “HW gospel” and intentionally non-idiomatic; refactoring risk is high because formulas appear hardware-validated rather than conventionally structured.

Study notes: follow the data flow in three stages: `get_surf_rq_param()`/`get_meta_and_pte_attr()` build per-surface fetch geometry, `handle_det_buf_split()` adjusts memory residency, then `dml20v2_rq_dlg_get_dlg_params()` turns geometry plus timing/watermarks into fixed-point register payloads. The most hardware-relevant state lives in `mode_lib->ip` and `mode_lib->soc`, so those definitions are the next place to study.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.h`

Purpose: public declaration layer for the DCN2 v2 calculator implemented in the companion `.c` file. It exposes the register-generation API for callers that need either RQ-only output or full DLG/TTU output.

Important symbols/configuration: declares `dml20v2_rq_dlg_get_rq_reg()` and `dml20v2_rq_dlg_get_dlg_reg()` with the same parameter model as the non-v2 header, including the policy booleans for power-state, VM, viewport, and immediate-flip assumptions. The interface is centered on `display_mode_lib` plus helper-defined register and pipe structs.

Dependencies: includes `../display_rq_dlg_helpers.h`; the declared API is therefore dependent on that shared type layer. `struct display_mode_lib` is only forward-declared here.

Integration role: this header is the versioned entry point that lets other DML/DC code select the “20v2” implementation without knowing internal helper routines. It preserves a stable call contract while the `.c` file contains the hardware formulas.

Risks and study notes: the surface area is small, but the broad parameter list signals hidden complexity and version skew risk between `20` and `20v2`. Since the booleans are part of the exported API, verify actual implementation support before assuming each flag changes behavior.
