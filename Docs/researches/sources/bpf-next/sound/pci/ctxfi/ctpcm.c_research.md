# Research: sources/bpf-next/sound/pci/ctxfi/ctpcm.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctpcm.c`
- Purpose: ALSA PCM device implementation for `ctxfi` playback/capture streams, including SPDIF passthrough handling and timer hookup.
- Important symbols/config: `ct_pcm_playback_hw`, `ct_spdif_passthru_playback_hw`, `ct_pcm_capture_hw`; open/close/prepare/trigger/pointer ops; `ct_atc_pcm_free_substream()`; `ct_alsa_pcm_create()` with per-device chmap selection.
- Dependencies/integration: relies on `ct_atc` methods for resource allocation, prepare/start/stop/position, and on `cttimer.c` for period notifications. It exposes the DSP transport abstractions as ALSA PCM devices.
- Risks/study notes: `hw_params` only releases prior resources, actual engine setup is delegated elsewhere; `FRONT` playback expands to 8 channels; trigger handlers accept unsupported commands by doing nothing or stopping, so behavior audit belongs in `ct_atc` methods.
