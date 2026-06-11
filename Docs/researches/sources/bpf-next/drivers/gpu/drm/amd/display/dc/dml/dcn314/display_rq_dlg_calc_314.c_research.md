# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.c

Source group: `group-001407-b91d23e1f0a4`
Grouped report: `Docs/researches/groups/group-001407-b91d23e1f0a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.c`
Purpose: core DCN3.14 request-queue (`RQ`), display logic generator (`DLG`), and time-to-use (`TTU`) calculator. It converts source/surface/timing/scaler/DML-VBA inputs into register-ready structs for HUBP/DLG/TTU programming.

Important symbols/configuration:
- Front-door APIs:
  - `dml314_rq_dlg_get_rq_reg(...)`
  - `dml314_rq_dlg_get_dlg_reg(...)`
- Surface/request helpers:
  - `CalculateBytePerPixelAnd256BBlockSizes(...)`: maps source format and tiling to byte-per-pixel and 256B block geometry.
  - `is_dual_plane(...)`: identifies 4:2:0 / RGBE-alpha dual-plane layouts.
  - `handle_det_buf_split(...)`: decides DET buffer split and whether 128B requests are needed.
  - `get_meta_and_pte_attr(...)`: computes swath, meta, dpte, chunk, row, and group sizing.
  - `get_surf_rq_param(...)` / `dml_rq_dlg_get_rq_params(...)`: build per-pipe/per-plane RQ model state.
- Register extraction:
  - `extract_rq_sizing_regs(...)`
  - `extract_rq_regs(...)`
- DLG/TTU computation:
  - `get_refcyc_per_delivery(...)`: central refclk-cycle delivery timing helper.
  - `calculate_ttu_cursor(...)`: cursor-specific request cadence logic.
  - `dml_rq_dlg_get_dlg_params(...)`: large routine that mixes local geometry math with many VBA getter outputs and writes final `display_dlg_regs_st` / `display_ttu_regs_st`.

Dependencies:
- Includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and its local header.
- Uses many DML math/logging/assert helpers: `dml_log2`, `dml_floor`, `dml_ceil`, `dml_pow`, `dml_round_to_multiple`, `dml_min`, `dml_print`, `ASSERT`.
- Pulls numerous timing/prefetch/watermark values from external VBA helper functions such as `get_vstartup`, `get_dst_y_prefetch`, `get_refcyc_per_line_delivery_*`, `get_wm_*`.

Integration role:
- This file is the bridge between abstract DML/VBA bandwidth results and concrete hardware register programming fields.
- It also reconciles pipe-local geometry with system-level decisions such as ODM combine, host VM, interlace, cursor support, immediate flip, and dynamic metadata.
- The outputs are meant to be consumed directly by register programming paths in the display driver.

Risks:
- Heavy use of implicit units and fixed-point encodings (`* 2^19`, `* 2^10`, `* 2^2`) makes misuse easy.
- Many branches depend on format/tiling/layout special cases; adding a new format or tiling mode is error-prone.
- Several comments show known uncertainty or technical debt: `FIXME`, “magic!”, “TODO”, warning prints, and assumptions like `src->num_cursors <= 1`.
- Integer truncation and mixed integer/float math are common; small boundary mistakes could change programmed register values.
- Debug prints are unconditional in some paths, while others are gated by `__DML_RQ_DLG_CALC_DEBUG__`, so logging behavior is uneven.

Study notes:
- A useful reading order is: format/block sizing -> DET split -> meta/PTE geometry -> RQ reg extraction -> DLG/TTU assembly.
- Watch how `rq_param` carries three layers of state: `sizing`, `dlg`, and `misc`.
- The code repeatedly compares its locally derived numbers with “From VBA” values; that is a strong clue this implementation mirrors spreadsheet/model behavior and should be read as hardware-formatted post-processing, not an independent bandwidth solver.
