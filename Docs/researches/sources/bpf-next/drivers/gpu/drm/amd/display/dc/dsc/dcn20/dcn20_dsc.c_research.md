# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.c`
Purpose: DCN2.0 hardware backend for a DSC encoder, wiring generic config logic to actual registers and PPS packing. Key symbols: `dsc2_construct`, `dsc2_get_enc_caps`, `dsc2_validate_stream`, `dsc2_set_config`, `dsc2_enable/disable/disconnect`, `dsc_prepare_config`, and `dsc_write_to_registers`; `dcn20_dsc_funcs` is the vtable exported to the rest of DC. Dependencies: `drm_dsc_helper` for PPS payload packing, `rc_calc`/`dscc_compute_dsc_parameters` for rate-control math, and register helper macros for MMIO programming; integration role is turning `struct dsc_config` into register state plus OPTC-side metadata. Risks/study notes: `dsc_prepare_config` is the critical validation boundary and enforces BPP/line-buffer/version constraints twice (ASSERT + runtime check); slice width is ceiling-divided with optional padding, so mismatch between picture width and slices is tolerated only horizontally; register programming differs for native 4:2:0/4:2:2 because `BITS_PER_PIXEL` uses x32 representation.
