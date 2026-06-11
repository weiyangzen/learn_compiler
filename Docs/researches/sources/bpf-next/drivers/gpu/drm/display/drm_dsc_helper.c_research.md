# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dsc_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dsc_helper.c`
- Purpose: shared DRM DSC helper layer for building DisplayPort/MIPI DSC PPS payloads, filling mostly spec-defined defaults, selecting rate-control tables, computing derived RC parameters, and dumping configs for debug.
- Important symbols: `drm_dsc_dp_pps_header_init()`, `drm_dsc_pps_payload_pack()`, `drm_dsc_set_const_params()`, `drm_dsc_set_rc_buf_thresh()`, `drm_dsc_setup_rc_params()`, `drm_dsc_compute_rc_parameters()`, `drm_dsc_dump_config()`. `DSC_BPP(bpp)` encodes bpp in Q4 fixed-point (`bpp << 4`).
- Configuration/data model: `struct drm_dsc_config` is the central mutable config; large static tables (`rc_parameters_pre_scr`, `_1_2_444`, `_1_2_422`, `_1_2_420`) map `(bits_per_pixel, bits_per_component)` to recommended RC values. `get_rc_params()` does a linear sentinel-terminated lookup.
- Dependencies/integration: depends on DP/DSC protocol definitions from `drm_dp_helper.h` and `drm_dsc_helper.h`, endian helpers (`cpu_to_be16`), fixed-point print helpers, and DRM debug printers. Exports symbols for encoder/connector drivers to assemble sink-facing DSC state.
- Risks: many helpers assume required `drm_dsc_config` fields were already populated; `drm_dsc_setup_rc_params()` and `drm_dsc_compute_rc_parameters()` return `-EINVAL`/`-ERANGE` for unsupported or inconsistent combinations. Packing code relies on exact PPS struct size and fixed bitfield layout. `range_bpg_offset` is masked to 6 bits because tables contain signed 2’s-complement values.
- Study notes: `drm_dsc_compute_rc_parameters()` is the derived-math core: computes `slice_chunk_size`, mux overhead, scale intervals, `final_offset`, `nfl_bpg_offset`, `slice_bpg_offset`, `rc_bits`, and `initial_dec_delay`. Native 4:2:0/4:2:2 modes halve width for group/chunk calculations. The debug dump functions are useful for correlating chosen table values with computed fields.
