# Research: sources/bpf-next/sound/firewire/bebob/bebob_pcm.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_pcm.c`
Purpose: ALSA PCM frontend for BeBoB duplex streams.

Important symbols/configuration: rate/channel HW rules from discovered formations, `pcm_open/hw_params/hw_free/prepare/trigger/pointer/ack`, and `snd_bebob_create_pcm_devices()`. Dependencies/integration: constrains ALSA runtime from BeBoB formation tables and AMDTP AM824 limits, then delegates reservation/start to `snd_bebob_stream_*`. Risks/study notes: rate becomes fixed when using external clock or when another substream already reserved the domain; `substreams_counter` transitions are delicate because MIDI and PCM share the same reservation model.
