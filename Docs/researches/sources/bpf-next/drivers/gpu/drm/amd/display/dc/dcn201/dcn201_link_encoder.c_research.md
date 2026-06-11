# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.c`
DCN2.01 link encoder mostly reuses DCN10/DCN20 behavior but overrides USB-C alt-mode capability logic. `dcn201_link_encoder_get_max_link_cap()` limits combo-PHY links to two lanes when DP-alt is active, `dcn201_link_encoder_is_in_alt_mode()` interprets `RDPCS_PHY_DPALT_DISABLE`, and `dcn201_link_encoder_construct()` populates the base encoder, preferred DIG, VBIOS-derived capabilities, and function table. Risks/study notes: constructor only handles transmitters A/B in the visible switch, which is likely SoC-specific; most protocol behavior is inherited, so debugging requires following the older encoder implementations too.
