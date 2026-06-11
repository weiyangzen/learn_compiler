# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.c

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.c`
- Purpose: stores generated EASF scaler coefficient tables and EASF-specific register lookup tables, then selects the correct set based on tap count and scale ratio.
- Important symbols: `easf_filter_*` arrays for 3/4/6 taps at 64 phases; parallel `_s1_12` tables converted from legacy S1.10; `scale_ratio_to_reg_value_lookup` tables for BF3 mode, reducer gains, ring gains, and 3-tap tilt/slope tuning.
- Integration role: `spl_dscl_get_easf_filter_coeffs_64p*()` returns static coefficient pointers; `spl_set_filters_data()` writes `dscl_prog_data->{filter_h,filter_v,...}` and switches between normal filters and EASF filters, notably using `recip_ratios` for EASF because the new coefficient convention is output/input.
- Dependencies and risks: depends on `spl_fixed31_32`, `dscl_prog_data`, `spl_scaler_data`, normal filter selection from `dc_spl_scl_filters.c`, and `SPL_BREAK_TO_DEBUGGER()`. All bucket selection uses `<`, so exact threshold ratios (for example `3/10`, `4/10`, `9/10`) fall into the next bucket; unsupported taps return `NULL`/`0` after a debug break. Study note: comments indicate these tables were MATLAB-generated.
