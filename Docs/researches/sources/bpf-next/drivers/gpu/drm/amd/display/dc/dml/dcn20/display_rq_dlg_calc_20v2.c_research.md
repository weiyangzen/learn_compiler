# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.c

Source group: `group-001401-33d42664d4af`
Grouped report: `Docs/researches/groups/group-001401-33d42664d4af_research.md`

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
