# Research: sources/bpf-next/drivers/gpu/drm/radeon/dce3_1_afmt.c

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/dce3_1_afmt.c`
Purpose: DCE3.x audio formatter support for HDMI/DP. It programs sink audio capabilities, audio clock DTOs, HDMI ACR values, packet emission, and AVMUTE state.

Important symbols/configuration:
- Speaker allocation writers: `dce3_2_afmt_hdmi_write_speaker_allocation()`, `dce3_2_afmt_dp_write_speaker_allocation()`.
- SAD programming: `dce3_2_afmt_write_sad_regs()` maps CEA SAD formats to codec descriptor registers via `eld_reg_to_type`.
- Audio DTO: `dce3_2_audio_set_dto()` selects DTO0/DTO1 based on `dig->dig_encoder` and chooses `dto_phase`/wallclock ratio from the target pixel clock.
- HDMI transport helpers: `dce3_2_hdmi_update_acr()`, `dce3_2_set_audio_packet()`, `dce3_2_set_mute()`.

Dependencies:
- Uses `linux/hdmi.h`, `drm/drm_edid.h`, Radeon core/audio headers, and `r600d.h` register definitions.
- Reads `struct cea_sad`, `struct drm_encoder`, `struct radeon_encoder_atom_dig`, and hardware endpoint registers.

Integration role:
- Converts parsed EDID/ELD audio capabilities into hardware codec register state.
- Keeps HDMI/DP audio transport synchronized with the active pixel clock.

Risks:
- This path hardcodes endpoint/pin `0`; it is less dynamic than later DCE generations.
- Most functions assume encoder-private structures are valid; only DTO code explicitly checks some nulls.
- Codec coverage is selective: unsupported/omitted descriptor slots stay zero.
- Packet settings use fixed magic values like `HDMI0_AUDIO_PACKETS_PER_LINE(3)`.

Study notes:
- The PCM SAD path aggregates `stereo_freqs` specially, while compressed formats stop after the best matching descriptor.
- Compare with DCE6: the same SAD/speaker logic exists, but DCE6 adds per-pin routing and indexed endpoint access.
