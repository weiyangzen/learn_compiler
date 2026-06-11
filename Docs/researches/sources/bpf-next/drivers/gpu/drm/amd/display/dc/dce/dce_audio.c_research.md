# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c`
- Purpose: DCE audio backend for HDMI/DP/DP-MST; implements `audio_funcs` for Azalia register access, sink descriptor programming, HBR exposure, wall DTO setup, endpoint validation, init/create/destroy.
- Important symbols/config: `write_indirect_azalia_reg`/`read_indirect_azalia_reg`, `check_audio_bandwidth_hdmi`, `check_audio_bandwidth_dp`, `calculate_required_audio_bw_in_symbols`, `calculate_available_hblank_bw_in_symbols`, `dce_aud_az_configure`, `dce_aud_wall_dto_setup`; depends on `fixed31_32`, link-rate enums, `audio_info`, `audio_crtc_info`, `audio_dp_link_info`, and register helpers/macros.
- Integration role / risks / study notes: converts EDID-derived audio capabilities into Azalia pin/function registers and DTO programming; visible risks include sparse validation (`audio_info` dereferenced in `dce_aud_az_configure`), TODO-marked writes to possibly read-only/global regs, DP 8b/10b SST bandwidth path explicitly skipped, and hand-packed `display_name[0..17]` register writes that assume fixed sink-name storage.
