# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.c

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.c`
This file translates DML/VBA results into DCN32 request-queue, deadline-generator, and TTU register structs via `dml32_rq_dlg_get_rq_reg()` and `dml32_rq_dlg_get_dlg_reg()`. Important local logic includes `is_dual_plane()`, fixed-point/log2 register encodings, special handling for `dm_rgbe_alpha`, detile-buffer luma/chroma partitioning, ODM-combine blank-end offsets, and assert/clamp checks for hardware field widths. It integrates directly with `display_mode_lib` through many `get_*` VBA accessors; risks are heavy reliance on assertions and magic thresholds (`htotal <= 75`, cursor count `<= 1`), plus unit conversion churn from microseconds to refclk cycles to packed register fields, so tracing one pipe end-to-end is the best study path.
