# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.c`
- Purpose: base DCN2.0 Display Clock Control Generator implementation.
- Important symbols/config: `dccg2_update_dpp_dto`, `dccg2_get_dccg_ref_freq`, `dccg2_set_fifo_errdet_ovr_en`, `dccg2_otg_add_pixel`, `dccg2_otg_drop_pixel`, `dccg2_init`, `dccg2_allow_clock_gating`, `dccg2_enable_memory_low_power`, plus factory/destructor `dccg2_create` and `dcn_dccg_destroy`.
- Dependencies/integration/risk: depends on register helper macros and `dcn20_dccg.h`; it programs DTO ratios, reference-clock control, pixel add/drop, and a few hardcoded init values. Risks are hardware-magic constants in `dccg2_init` and the assumption that non-xtalin refclock sources are invalid/unobservable.
