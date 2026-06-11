# Research: sources/bpf-next/sound/x86/intel_hdmi_audio.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/x86/intel_hdmi_audio.h`
- Purpose: local driver-private types for Intel HDMI audio.
- Important symbols/configuration: speaker placement enum, `cea_channel_speaker_allocation`, `channel_map_table`, `pcm_stream_info`, `struct snd_intelhad`, `struct snd_intelhad_card`.
- Dependencies: `intel_hdmi_lpe_audio.h` for register unions/constants; ALSA PCM/jack/chmap types.
- Integration role: `snd_intelhad` stores per-port runtime state such as connection status, ELD, pipe/port mapping, BD ring positions, cached `AUD_CONFIG`, work item, and jack handle.
- Risks: `pcm_ctx[3]` hardcodes three ports in `snd_intelhad_card`; correctness depends on platform data not exceeding that.
- Study notes: field comments are useful for mapping MMIO/ring-buffer logic in the `.c` file back to state variables.
