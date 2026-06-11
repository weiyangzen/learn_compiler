# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.c`
Implements HDMI/DP audio formatter control for DCN3: `afmt3_setup_hdmi_audio()`, `afmt3_setup_dp_audio()`, `afmt3_se_audio_setup()`, `afmt3_audio_mute_control()`, and `afmt3_audio_info_immediate_update()`. Important local logic is `speakers_to_channels()`, which maps `audio_speaker_flags` to CEA channel allocation, while integration happens through an AFMT vtable and optional `afmt_poweron/afmt_powerdown` hooks. Risks/study notes: channel mapping policy is hard-coded, some register comments imply provisional settings, and mute behavior toggles both packet transmission and optional power state.
