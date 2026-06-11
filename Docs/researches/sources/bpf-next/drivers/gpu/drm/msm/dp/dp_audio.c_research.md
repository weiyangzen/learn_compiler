# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_audio.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_audio.c`
- Purpose: DisplayPort audio programming for SDP packets, ACR, safe-to-exit tuning, and enable/disable sequencing.
- Important symbols: `struct msm_dp_audio_private`; SDP helpers for stream/timestamp/infoframe/copy-management/ISRC; `msm_dp_audio_setup_acr()` selects hardware mode by link bandwidth code; `msm_dp_audio_prepare()` validates `power_on`, stores channel count, programs SDP/ACR/safe-exit, enables audio, and signals display start; `msm_dp_audio_shutdown()` disables audio only if it had actually been enabled.
- Dependencies: DP bridge/display structures, DP register definitions, SDP pack helper, HDMI codec params, DP display audio handshake helpers.
- Integration role: adapts Linux HDMI-codec style audio requests into DP controller register writes and display clock-lifetime signaling.
- Risks: code relies on DP driver to have clocks powered before codec callbacks; `msm_dp_audio_prepare()` gates on `power_on` rather than connector state, so sequencing elsewhere must keep that flag accurate.
- Study notes: SDP header fields are mostly hard-coded packet types; `HB3` for stream SDP is `channels - 1`, matching IEC channel-count encoding expectations.
