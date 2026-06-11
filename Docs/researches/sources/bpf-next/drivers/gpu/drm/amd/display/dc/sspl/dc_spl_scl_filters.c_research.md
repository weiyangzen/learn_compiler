# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.c

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.c`
- Purpose: stores the non-EASF DSCL filter kernels for 2-8 taps, 64 phases, using Modified Lanczos coefficients in S1.12 format.
- Important symbols: `filter_{2..8}tap_64p*` tables, grouped into coarse ratio buckets: upscale (`< 1.0`) and downscale buckets near `4/3`, `5/3`, and `>= 5/3`; `spl_dscl_get_filter_coeffs_64p()` dispatches by tap count.
- Integration role: baseline scaler filter provider used when EASF is disabled and also as the fallback path inside `spl_set_filters_data()`.
- Dependencies and risks: depends on fixed-point helpers and `SPL_BREAK_TO_DEBUGGER()`. Exact bucket boundaries again use `<`, so exact `1.0`, `4/3`, and `5/3` ratios move to the next table; `taps == 1` intentionally returns `NULL`, and invalid taps trip a debug break.
