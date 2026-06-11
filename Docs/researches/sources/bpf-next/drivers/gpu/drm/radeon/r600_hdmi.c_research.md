# Research: sources/bpf-next/drivers/gpu/drm/radeon/r600_hdmi.c

Source group: `group-001784-686a516b6310`
Grouped report: `Docs/researches/groups/group-001784-686a516b6310_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r600_hdmi.c`
Purpose: HDMI audio/control support for R600-era display blocks: detect current audio stream parameters, program HDMI ACR and infoframes, manage AFMT/HDMI enablement, mute state, and audio packet transport.

Important symbols/configuration:
- `r600_audio_status()` reads hardware audio state from `R600_AUDIO_RATE_BPS_CHANNEL` and `R600_AUDIO_STATUS_BITS`, producing `struct r600_audio_pin`.
- `r600_audio_update_hdmi()` is a workqueue callback that refreshes cached audio status and pushes updates to all digital encoders when needed.
- `r600_audio_enable()` toggles global/pin audio enable bits in `AZ_HOT_PLUG_CONTROL`; `r600_audio_get_pin()` exposes the single supported pin on 6xx-NI.
- `r600_hdmi_update_acr()` programs CTS/N values for 32/44.1/48 kHz families.
- `r600_set_avi_packet()`, `r600_hdmi_update_audio_infoframe()`, `r600_set_vbi_packet()`, and `r600_set_audio_packet()` write HDMI infoframe/packet registers.
- `r600_hdmi_buffer_status_changed()` and `r600_hdmi_is_audio_buffer_filled()` provide a simple edge detector around HDMI audio FIFO state.
- `r600_hdmi_audio_set_dto()` selects/programs DTO0 or DTO1 based on the encoder path.
- `r600_hdmi_update_audio_settings()` rebuilds the HDMI audio infoframe from current hardware audio status using the Linux HDMI infoframe helpers.
- `r600_hdmi_enable()` handles pre-DCE3 manual routing and AFMT IRQ enable/disable.

Dependencies/integration:
- Uses Linux HDMI helpers (`hdmi_audio_infoframe_*`), DRM encoder lists, Radeon encoder private data (`enc_priv`, `afmt`), audio IRQ helpers, and many display/audio register macros.
- Integrates display pipe routing, audio transport state, and workqueue-driven status refresh.

Risks:
- Manual stream routing for older ASICs is encoder-ID dependent and easy to break if the mapping is wrong.
- Unknown audio sample-width encodings fall back to 16-bit with an error log.
- Buffer-filled state is sampled rather than event-queued, so transient FIFO behavior may be missed.
- Only one audio pin is exposed here for the covered families.

Study notes:
- The core mental model is “read live audio state from one hardware pin, then mirror it into each active HDMI encoder’s infoframe/packet registers.”
- Review this together with register definitions in `r600_reg.h` and AFMT object setup elsewhere to understand the offset-based multi-instance programming.
