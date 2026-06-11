# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_pcm.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_pcm.c`
- Purpose: ALSA PCM implementation for Fireworks devices with rate-dependent channel counts.
- Important symbols/configuration: `freq_table[]` models three multiplier modes. `snd_efw_get_multiplier_mode()` maps a concrete rate to mode 0/1/2. Capture/playback formats are `AM824_IN_PCM_FORMAT_BITS` / `AM824_OUT_PCM_FORMAT_BITS`, not fixed `S32`.
- Dependencies/integration: Uses firmware-discovered supported rates and channel counts from `struct snd_efw`, command helpers for clock/rate reads, `snd_efw_stream_*()` for reservation/start/stop, and `amdtp_am824_add_pcm_hw_constraints()`.
- Risks: Runtime channel limits do not account for finer digital-interface restrictions mentioned in comments; blank PCM channels are expected to carry zeros. As in Digi, external clock or existing reservations can hard-fix rate/period/buffer choices at open time.
- Study notes: This file’s comments are valuable for protocol semantics: multiplier mode changes mostly affect digital I/O channel availability.
