# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.c`
- Purpose: core software scaler pipeline that computes DSCL programming data: recout geometry, scaling ratios, taps, viewport/inits, EASF policy, and iSharp policy/data.
- Important symbols: geometry helpers (`intersect_rec`, `shift_rec`, `calculate_plane_rec_in_timing_active`, `calculate_mpc_slice_in_timing_active`, `calculate_odm_slice_in_timing_active`), scaler stages (`spl_calculate_recout`, `spl_calculate_scaling_ratios`, `spl_calculate_inits_and_viewports`, `spl_get_optimal_number_of_taps`), and public APIs `spl_calculate_scaler_params` / `spl_get_number_of_taps`.
- Dependencies: SPL type/fixed-point infrastructure, filter/EASF/iSharp helpers, callback `spl_calc_lb_num_partitions`, and `dscl_prog_data` layout that mirrors hardware programming fields.
- Integration role: this is the software model that turns plane/stream/ODM/MPC configuration into concrete scaler register payloads for the display pipeline.
- Risks: many coordinate spaces are transformed in sequence, so off-by-one/rounding bugs are plausible; several hard assumptions are only guarded by asserts; `enable_easf()` returns a “skip” boolean despite its name; viewport clamping can mask invalid geometry instead of failing it.
- Study notes: the processing order matters: recout -> ratios -> viewport size -> tap selection -> init/viewport offsets -> DSCL struct -> EASF/iSharp enrichment. The comments around stream-source vs timing-active space are the key conceptual map.
