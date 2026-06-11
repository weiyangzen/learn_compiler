# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.c

Source group: `group-001400-24df99a801e2`
Grouped report: `Docs/researches/groups/group-001400-24df99a801e2_research.md`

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
