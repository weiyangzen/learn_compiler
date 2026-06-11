# Research: sources/bpf-next/sound/firewire/fireface/ff-pcm.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-pcm.c`
- Purpose: ALSA PCM implementation for Fireface hardware.
- Important symbols/configuration: Dynamic channel/rate constraints are derived from `ff->spec->{pcm_capture_channels,pcm_playback_channels}` and `snd_ff_stream_get_multiplier_mode()`. Format is always `SNDRV_PCM_FMTBIT_S32`.
- Dependencies/integration: Calls into `snd_ff_stream_*()` for reserve/start/stop/locking, `amdtp_ff_add_pcm_hw_constraints()` for sample-width rules, and protocol `get_clock()` indirectly via stream code/open-time checks.
- Risks: Open-time rate restrictions differ for internal vs external clock. For internal clock with already-reserved substreams, period/buffer sizes are hard-fixed to domain state, which can surprise clients reopening the device.
- Study notes: This is structurally parallel to Digi/Fireworks PCM code but uses Fireface specs and protocol clock callbacks instead of direct register access.
