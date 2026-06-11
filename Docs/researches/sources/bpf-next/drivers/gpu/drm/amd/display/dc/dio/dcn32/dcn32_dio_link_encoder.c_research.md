# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_link_encoder.c`
Purpose: DCN3.2 link encoder updates capability sourcing to connector-speed BIOS data and standardizes DMUB-only DP-alt querying. Important symbols: `enc32_hw_init` is the familiar AUX/TMDS init sequence; `dcn32_link_encoder_enable_dp_output` is effectively a no-op unless BIOS tables are allowed; `dcn32_link_encoder_is_in_alt_mode` and `_get_max_link_cap` use DMUB query results to gate USB-C lane count; `dcn32_link_encoder_construct` pulls HBR/UHBR/HDMI limits from `bp_connector_speed_cap_info`. Dependencies/integration: depends on DCN31 header functionality for DIO muxing but uses a narrower runtime vtable; connector-level rather than encoder-level BIOS capability is the main generation shift. Risks/study notes: `enable_dp_output` returning immediately when `avoid_vbios_exec_table` is true suggests the actual direct-programming path is elsewhere or incomplete in this subset; that is a key study point.
