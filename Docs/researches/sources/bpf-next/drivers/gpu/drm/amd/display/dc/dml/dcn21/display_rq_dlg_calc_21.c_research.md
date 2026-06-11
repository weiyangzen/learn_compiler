# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.c

Source group: `group-001403-29480b45140d`
Grouped report: `Docs/researches/groups/group-001403-29480b45140d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.c`

Purpose: DCN2.1 Display Mode Library implementation that derives request-queue sizing plus DLG/TTU register values from pipe/source/scaler/timing parameters. It converts high-level pipe descriptions into hardware-facing fields for detile buffer split, meta/PTE request geometry, prefetch timing, and per-request delivery cadence.

Important symbols/configuration:
- `get_bytes_per_element`, `is_dual_plane`, `get_blk_size_bytes`: format/tile helpers that drive all downstream sizing math.
- `get_meta_and_pte_attr()`: core geometry routine. Computes swath width, full swath bytes, meta row/chunk counts, DPTE row/group sizing, and writes into `display_data_rq_*` structs.
- `handle_det_buf_split()`: allocates DET between luma/chroma and decides when luma must fall back to 128B requests.
- `extract_rq_sizing_regs()` / `extract_rq_regs()`: convert byte counts/heights into encoded register fields via `dml_log2`, `dml_floor`.
- `dml_rq_dlg_get_dlg_params()`: main timing path. Pulls pipe/timing/scaler data, computes prefetch/vblank/flip/refclk-cycle quantities, fills `display_dlg_regs_st` and `display_ttu_regs_st`.
- `calculate_ttu_cursor()`: separate cursor TTU math keyed by cursor width and bpp.
- Hard-coded policy values are prominent: `chunk_bytes = 8192`, `meta_chunk_bytes = 2048`, `min_meta_chunk_bytes = 256`, fixed QoS levels, cursor chunk adjustments, and several “magic” limits for tiny `htotal`.

Dependencies:
- Heavily depends on DML helpers/macros from `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and the associated header types.
- Calls many external DML routines not defined here, such as `Calculate256BBlockSizes`, `get_tcalc`, `get_min_ttu_vblank`, `get_dst_y_prefetch`, `get_wm_*`, `get_dsc_delay`, and debug printers.
- Reads SoC/IP configuration from `mode_lib->ip` and `mode_lib->soc`; behavior changes with page size, DET size, DPTE/PDE buffer sizing, delay subtotals, and latency settings.

Integration role:
- Public entry points are `dml21_rq_dlg_get_rq_reg()` and `dml21_rq_dlg_get_dlg_reg()`.
- `dml21_rq_dlg_get_rq_reg()` is the RQ-only path for a single `display_pipe_params_st`.
- `dml21_rq_dlg_get_dlg_reg()` gathers system watermark context, recomputes RQ params for one pipe inside an `display_e2e_pipe_params_st` array, and emits DLG/TTU register structs used by DCN programming.

Risks:
- File explicitly preserves vendor-authored “HW gospel”; many odd formulas and constants are intentional and fragile.
- Extensive fixed-point packing plus `ASSERT` range checks means small upstream changes in clocks, ratios, or page/tile parameters can overflow register encodings.
- Several comments flag uncertainty or temporary behavior: ODM/hsplit handling, chroma DCC assumptions, metadata calculations, and magic `htotal <= 75` fallback.
- DET split logic assumes the passed configuration fits the buffer; failure path is not handled beyond comments.

Study notes:
- Read this as a pipeline: source format/tiling -> swath/meta/PTE geometry -> DET split -> register field extraction -> vblank/prefetch delivery timing.
- Track luma/chroma separately; most structs have `_l` and `_c` mirrors, but some chroma values are intentionally copied from luma.
- The key unit transitions are bytes/elements -> log2-encoded register fields and time in lines/us -> refclk cycles.
