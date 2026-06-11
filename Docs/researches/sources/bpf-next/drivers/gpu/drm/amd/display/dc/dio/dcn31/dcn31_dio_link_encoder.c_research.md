# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.c`
Purpose: DCN3.1 link encoder adds DIO PHY mux selection, USB-C DP-alt-mode awareness, and DMUB/DPIA-assisted DisplayPort enable/disable paths. Important symbols: `phy_id_from_transmitter`, `has_query_dp_alt`, and `query_dp_alt_from_dmub` abstract DMUB firmware querying; `dcn31_link_encoder_set_dio_phy_mux` selects HPO/DIO routing per UNIPHY; `dcn31_link_encoder_enable_dp_output`, `_enable_dp_mst_output`, and `_disable_output` split between legacy and mappable/DPIA paths; `dcn31_link_encoder_is_in_alt_mode` and `_get_max_link_cap` cap lanes for USB-C sharing. Dependencies/integration: depends on `link_enc_cfg`, `dc_dmub_srv`, `link_service`, ASIC revision checks, and DCN30 validation; it is the first visible generation where firmware-assisted routing materially changes encoder control flow. Risks/study notes: logic branches on firmware version and ASIC revision to avoid register hangs, so behavior is environment-sensitive; the minimal constructor intentionally creates a partially populated encoder object for DP-only use.
