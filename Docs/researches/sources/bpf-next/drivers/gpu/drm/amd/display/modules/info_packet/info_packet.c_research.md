# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/info_packet/info_packet.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/info_packet/info_packet.c`
- Purpose: implements VSC SDP, HDMI HF-VSIF, and adaptive-sync info-packet construction.
- Important symbols/config: VSC revision enum `vsc_packet_revision`; packet field masks/constants for VTEM and colorimetry; main builders `set_vsc_packet_colorimetry_data`, `mod_build_vsc_infopacket`, `mod_build_hf_vsif_infopacket`, `mod_build_adaptive_sync_infopacket[_v1/_v2]`.
- Dependencies: deep use of `dc_stream_state` timing/link fields, color-space enums, 3D timing/view format enums, and `dc_info_packet`.
- Integration role: translates stream/link capabilities into spec-encoded packet bytes used when programming HDMI/DP link sideband packets.
- Risks/study notes: logic is spec-constant heavy and sensitive to exact byte placement; colorimetry encoding intentionally special-cases some BT.2020 + gamma paths, so packet validation should start from this file.
