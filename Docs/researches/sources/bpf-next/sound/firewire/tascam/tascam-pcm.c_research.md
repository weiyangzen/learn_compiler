# Research: sources/bpf-next/sound/firewire/tascam/tascam-pcm.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam-pcm.c`
- Purpose: ALSA PCM frontend for TASCAM devices with fixed channel counts derived from model capabilities and optional ADAT/SPDIF.
- Important symbols: `pcm_init_hw_params()` computes fixed channel count and exposes four sample rates; `pcm_open()` pins rate/period/buffer when clock is external or another substream is active; `pcm_hw_params()` reserves duplex session; prepare/trigger/pointer/ack map to AMDTP domain helpers.
- Dependencies: `snd_tscm_stream_*`, `amdtp_tscm_add_pcm_hw_constraints()`, and model spec from `tascam.h`.
- Integration role: ALSA-facing layer above the TASCAM duplex stream/session manager.
- Risks: Like MOTU, correctness depends on `substreams_counter` staying aligned with ALSA state transitions; only rates up to 96 kHz are advertised even though logic elsewhere encodes double-rate handling explicitly.
- Study notes: Channel count is fixed per model and direction, unlike OXFW/MOTU where runtime interface mode can change available channels.
