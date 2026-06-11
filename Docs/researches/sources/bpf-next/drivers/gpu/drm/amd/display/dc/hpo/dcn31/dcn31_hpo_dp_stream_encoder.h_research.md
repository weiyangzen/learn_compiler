# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.h`
- Purpose: declares the DCN3.1 HPO DP stream encoder type and its register/mask/shift metadata.
- Important symbols: manual `MSA_DATA_LANE_[0-3]` masks/shifts for easier MSA packing; `DCN3_1_HPO_DP_STREAM_ENC_REG_LIST`; `struct dcn31_hpo_dp_stream_encoder`; constructor prototype.
- Dependencies: includes `dcn30_vpg.h`, `dcn31_apg.h`, and `stream_encoder.h`.
- Integration role: lets platform code instantiate encoder objects with concrete register tables while reusing the common implementation.
- Risks/study notes: the mask/shift structs already include a DCN4.2-only `DP_STREAM_ENC_APG_CLOCK_EN` field so the same type can span newer hardware.
