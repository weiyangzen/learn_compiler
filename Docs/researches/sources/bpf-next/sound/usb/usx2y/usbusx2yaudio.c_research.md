# Research: sources/bpf-next/sound/usb/usx2y/usbusx2yaudio.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usbusx2yaudio.c`
- Purpose: legacy PCM transport for US-X2Y devices using paired isoch URBs and synchronous capture/playback scheduling.
- Important symbols/configuration: URB retire/prepare helpers, `usx2y_usbframe_complete()`, `usx2y_urbs_start()/release()`, `snd_usx2y_pcm_*` ALSA ops, hardcoded samplerate sequences `setrate_44100[]` / `setrate_48000[]`, and `usx2y_audio_create()`.
- Dependencies/integration: built around `struct snd_usx2y_substream` / `struct usx2ydev`; rate changes use bulk writes on endpoint 4; MIDI input is paused during format changes; hwdep PCM later includes this file directly for helper reuse.
- Risks/study notes: only 44.1/48 kHz are visible here, with opaque per-device register sequences; the driver enforces a single shared rate/format across all substreams; startup depends on matching capture/playback URB completion cadence and explicit state transitions, so it is fragile but readable.
