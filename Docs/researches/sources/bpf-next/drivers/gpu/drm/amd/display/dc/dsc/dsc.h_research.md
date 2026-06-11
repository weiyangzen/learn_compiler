# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dsc.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dsc.h`
Purpose: generic DSC interface contract for AMD display code. Key symbols: external input/output structs `dsc_config` and `dsc_optc_config`, debug/readback structs `dcn_dsc_state` and `dcn_dsc_reg_state`, encoder capability type `dsc_enc_caps`, and vtable `struct dsc_funcs`. Dependencies/integration: included by both policy code and per-generation backends; `display_stream_compressor` implementations fill this interface. Study note: `dsc_get_enc_caps` and `dsc_get_single_enc_caps` coexist, which explains why common code must detect whether a generation reports global or per-engine capabilities.
