# Research: sources/bpf-next/sound/firewire/digi00x/digi00x-pcm.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/digi00x/digi00x-pcm.c`
- Purpose: ALSA PCM front-end for Digi 002/003 capture/playback. It translates ALSA open/prepare/trigger/pointer/ack operations into duplex AMDTP stream control.
- Important symbols/configuration: `hw_rule_rate()`/`hw_rule_channels()` tie valid sample rates to channel counts via `snd_dg00x_stream_rates[]` and `snd_dg00x_stream_pcm_channels[]`. `pcm_init_hw_params()` fixes format to `SNDRV_PCM_FMTBIT_S32`, channels to 10..18, and rates to 44.1/48/88.2/96 kHz.
- Dependencies/integration: Relies on `snd_dg00x_stream_*()` for clock/rate reservation and stream lifetime, `amdtp_dot_*()` for packet-format-specific constraints/reset, and `amdtp_domain_*()` for pointer/ack paths. `snd_dg00x_create_pcm_devices()` binds one capture and one playback substream to the card.
- Risks: `substreams_counter` is incremented in `pcm_hw_params()` only from `OPEN` state and decremented in `pcm_hw_free()` only after transition away from `OPEN`; correctness depends on ALSA state sequencing. Open-time clock checks can force fixed rate/period/buffer constraints, so user-visible capabilities are dynamic.
- Study notes: Duplex is started from both prepare paths, but playback additionally resets DOT state with `amdtp_dot_reset()`. The driver treats external/non-internal clock as a hard limiter on runtime rate choice.
