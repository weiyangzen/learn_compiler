# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc_dpi.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc_dpi.c`
Purpose: converts between AMD/DRM DSC config representations and delegates final RC math to the upstream DRM DSC helper. Key symbols: `copy_pps_fields`, `copy_rc_to_cfg`, and `dscc_compute_dsc_parameters`; it also computes `bytes_per_pixel` in u3.28 from `slice_chunk_size/slice_width`. Dependencies/integration: depends on `drm_dsc_compute_rc_parameters`, `rc_params`, and `dscc_types.h`; it is the last algorithmic step before MMIO register values are derived. Risks/study notes: it selectively copies fields rather than cloning the whole struct, so missing-field drift against `struct drm_dsc_config` is a maintenance risk; signed `range_bpg_offset` is truncated to 6 bits explicitly.
