# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.c

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.c`
- Purpose: DCN3.0 request-queue, display-logic-generator, and TTU calculator. It converts per-pipe source/scaler/timing/clock inputs into `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st`.
- Important symbols: `is_dual_plane()` classifies formats needing luma/chroma handling; `get_refcyc_per_delivery()` is the core refclk pacing formula reused for line/request/cursor delivery; `get_meta_and_pte_attr()` derives swath, meta, dPTE, and group geometry; `handle_det_buf_split()` decides 256B vs 128B request behavior and detile buffer split; `dml30_rq_dlg_get_rq_reg()` and `dml30_rq_dlg_get_dlg_reg()` are the public entry points.
- Dependencies: relies heavily on DML math/helpers from `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, `display_mode_vba_30.h`, plus many external calculators such as `get_tcalc`, `get_min_ttu_vblank`, `get_dst_y_prefetch`, `get_wm_*`, `get_dsc_delay`, and pretty-printers like `print__rq_regs_st`.
- Integration role: this is the bridge from abstract DML timing/bandwidth state to hardware-programmable register fields. It consumes `display_pipe_params_st` / `display_e2e_pipe_params_st` and the current `mode_lib` IP/SOC tables, so SoC-specific bounding boxes directly shape its results.
- Risks: dense fixed-point/log2 arithmetic assumes nonzero valid dimensions; many register range checks are `ASSERT`s only. There are explicit hacks/TODOs: 4:2:0 DCC paths reuse luma values, dynamic metadata VM handling is called a hack, ODM logic depends on `full_recout_width`, and several hard-coded expansion/QoS values are not parameterized. Global correctness is sensitive to input consistency such as pitch, viewport, page size, and det buffer size.
- Study notes: the flow is `get_surf_rq_param` -> `dml_rq_dlg_get_rq_params` -> `extract_rq_regs` for RQ, and `dml_rq_dlg_get_dlg_params` for DLG/TTU. For reverse-engineering, track swath width/height, `req_per_swath_ub`, `dpte_groups_per_row_ub`, and `meta_chunks_per_row_ub`; those fan out into most register fields.
