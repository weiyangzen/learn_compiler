# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.c`
- Purpose: mixed utility layer for copying DML config fragments, mapping pipe/plane identities, extracting clocks/watermarks, computing DLG/RQ outputs, handling DET allocation, and a few format/timing helpers.
- Important symbols: copy helpers for timing/plane/surface/output, `is_dp2p0_output_encoder`, `is_dtbclk_required`, `dml2_copy_clocks_to_dc_state`, `dml2_calculate_rq_and_dlg_params`, `dml2_extract_watermark_set`, `dml2_extract_writeback_wm`, `dml2_apply_det_buffer_allocation_policy`, `dml2_verify_det_buffer_configuration`, `dml2_is_stereo_timing`.
- Dependencies: uses DML getters heavily after mode programming, DC bandwidth context structures, mapping scratch in `dml2_context`, and the register calculators in `dml_display_rq_dlg_calc`.
- Integration role: this is the operational glue after DML has accepted a configuration; it transfers calculated clocks, DET sizes, register blocks, and watermarks back into `dc_state`.
- Risks: visible null-safety holes exist, notably `dml2_extract_writeback_wm` dereferencing `context->res_ctx.pipe_ctx[i].stream` without a per-index null guard; DET rounding masks with `~0x3F`, implicitly assuming 64KB segments rather than `config.det_segment_size`.
- Study notes: the file duplicates `get_plane_id` logic seen in translation code and relies on scratch mappings being current; reading call order matters.
