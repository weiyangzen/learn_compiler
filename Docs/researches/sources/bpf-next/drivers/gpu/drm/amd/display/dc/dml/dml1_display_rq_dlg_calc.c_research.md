# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.c

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.c`
- Purpose: DCN1-era implementation for deriving request-queue sizing, detile-buffer split, DLG register values, and TTU/QoS parameters from a source pipe description and system timing/watermark inputs.
- Important symbols: `dml1_extract_rq_regs()` converts register-agnostic sizing into encoded register fields. `dml1_rq_dlg_get_rq_params()` builds `rq_param` from source format/tiling/pitch/viewport data. `dml1_rq_dlg_get_dlg_params()` computes active/prefetch/vblank/flip timing registers. Internals like `get_surf_rq_param()`, `handle_det_buf_split()`, `dml1_rq_dlg_get_row_heights()`, `get_refcyc_per_delivery()`, `get_swath_need()`, and `get_vratio_pre()` hold the core math.
- Dependencies: consumes `mode_lib->soc` and `mode_lib->ip` capabilities, source/destination pipe structs, DML math helpers from `dml_inline_defs.h`, and debug printers from `display_rq_dlg_helpers.h`. It also depends on enum values like `dm_sw_linear`, `dm_vert`, `dm_420_10`, and cursor formats.
- Integration role: bridges the generic DML model to hardware-programmable RQ/DLG/TTU registers. It is the main place where viewport geometry, tiling, VM/DCC usage, interlace, and split-pipe behavior become exact register numbers.
- Risks: many fixed constants are baked in (`8192` chunk bytes, `2048` meta group, `24` DCFCLK cycles for prefetch XY calc, QoS defaults), so portability across generations is intentionally limited. Several comments call out workarounds and assumptions, including the `DEGVIDCN10-137` bug workaround and incomplete 4:2:2 / 4:2:0 handling. The code relies on `ASSERT()` for invalid states instead of returning structured errors.
- Study notes: row-height logic appears twice: once inline in `get_surf_rq_param()` and once as `dml1_rq_dlg_get_row_heights()`, with a consistency assertion between them. That duplication is a maintenance hotspot. Also note how interlace halves some vertical timing quantities and how hsplit pipes use `full_recout_width` when available.
