# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_info_packet.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_info_packet.h`
- Purpose: public API for building DP/HDMI info packets and adaptive-sync packets.
- Important symbols: `set_vsc_packet_colorimetry_data`, `mod_build_vsc_infopacket`, `mod_build_hf_vsif_infopacket`, adaptive-sync enums/types (`adaptive_sync_type`, `adaptive_sync_sdp_version`, `AS_Df_params`), and adaptive-sync packet builders.
- Dependencies: includes `dm_services.h` and `mod_shared.h`; forward-declares `dc_stream_state`, `dc_info_packet`, `mod_vrr_params`.
- Integration role: provides a narrow, reusable builder interface consumed by display programming paths.
- Risks/study notes: mostly interface-only; semantics depend on spec encoding in the `.c` implementation rather than being obvious from the prototypes.
