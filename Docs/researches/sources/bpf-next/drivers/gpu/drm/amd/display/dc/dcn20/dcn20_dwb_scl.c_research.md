# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb_scl.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb_scl.c`
Implements DCN2 writeback scaler programming, with a large built-in coefficient table library keyed by tap count and coarse scale-ratio buckets. Main logic lives in `wbscl_get_filter_coeffs_16p()`, `wbscl_set_scaler_filter()`, `dwb_program_horz_scalar()`, and `dwb_program_vert_scalar()`, using fixed31_32 math to derive scale ratios, phase init values, tap counts, and coefficient RAM writes. Risks/study notes: this is binary-tooling-relevant data-heavy code; tap/rate selection errors directly change output quality, and the chroma filter-selection path passes `dc_fixpt_from_int(h_ratio_luma * 2)`/`v_ratio_luma * 2`, which appears to use the register-encoded ratio rather than the original fixed-point ratio and deserves scrutiny.
