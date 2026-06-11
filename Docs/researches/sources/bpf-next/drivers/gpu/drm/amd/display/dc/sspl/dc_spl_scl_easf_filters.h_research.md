# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.h`
- Purpose: public EASF scaler header for filter selection and EASF register-value helpers.
- Important symbols: `struct scale_ratio_to_reg_value_lookup` and the exported selectors such as `spl_get_v_bf3_mode()`, `spl_get_reducer_gain6()`, `spl_get_gainRing4()`, and `spl_dscl_get_easf_filter_coeffs_64p*()`.
- Integration role: defines the interface used by scaler-programming code to fetch both coefficient tables and per-ratio hardware tuning values.
- Risks/study notes: returned coefficient pointers have implicit sizes derived from tap count; the API exposes raw table selection only, so callers must already know the table layout and ratio convention.
