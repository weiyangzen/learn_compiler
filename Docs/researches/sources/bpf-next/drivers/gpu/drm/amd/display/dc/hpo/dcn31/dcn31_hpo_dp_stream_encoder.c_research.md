# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.c`
- Purpose: implements DCN3.1 HPO DP stream encoding: clock/reset sequencing, blank/unblank, MSA and pixel-format programming, SDP/GSP packet emission, DSC PPS transport, stream-to-link mapping, and audio enablement.
- Important symbols: `dcn31_hpo_dp_stream_enc_set_stream_attribute` is the core timing/MSA packer; `dcn31_hpo_dp_stream_enc_update_dp_info_packets` pushes VSC/SPD/HDR/adaptive-sync packets through `vpg`; `dcn31_hpo_dp_stream_enc_set_dsc_pps_info_packet` sends 128-byte PPS over GSP11-14; `dcn31_hpo_dp_stream_enc_audio_*` couples SDP audio control with `apg`.
- Dependencies: depends on `vpg`, `apg`, timing/color enums, `reg_helper.h`, and DP infoframe constants.
- Integration role: generation-specific implementation behind `struct hpo_dp_stream_encoder_funcs` for HPO stream generation.
- Risks/study notes: interlace is explicitly unsupported and breaks to debugger; enabling CRC is hardcoded in unblank “for debug”; `dmdata_packet_enabled` is read but unused in `update_dp_info_packets`.
