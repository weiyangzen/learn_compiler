# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.c

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.c`
- Purpose/integration: DCN42 link encoder specialization; mostly reuses DCN35/DCN32/DCN401 behavior but adds HPD sense/filter helpers and a constructor that populates feature flags from VBIOS.
- Key symbols/deps: `dcn42_get_hpd_state()`, `dcn42_program_hpd_filter()`, `dcn42_link_encoder_construct()`; depends on `dcn10_link_encoder`/`dcn20_link_encoder`, BIOS `get_connector_speed_cap_info`, HPD register macros, and inherited function implementations like `dcn35_link_encoder_enable_dp_output`.
- Risks/study notes: constructor hardcodes capability defaults then overrides from BIOS and debug flags; wrong VBIOS data, connector classification, or transmitter-to-engine mapping will misreport DP2/UHBR/HDMI support.
