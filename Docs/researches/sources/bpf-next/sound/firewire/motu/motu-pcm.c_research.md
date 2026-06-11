# Research: sources/bpf-next/sound/firewire/motu/motu-pcm.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-pcm.c`
- Purpose: ALSA PCM frontend for MOTU FireWire devices; maps ALSA open/prepare/trigger/pointer/ack lifecycle onto shared duplex AMDTP streams.
- Important symbols: `motu_rate_constraint()` and `motu_channels_constraint()` derive valid rate/channel pairs from `snd_motu_clock_rates[]` and `snd_motu_packet_format.pcm_chunks[]`; `init_hw_info()` selects tx/rx stream and installs ALSA hw rules; `pcm_hw_params()` reserves duplex resources and increments `substreams_counter`; `capture_prepare()`/`playback_prepare()` start duplex and bind PCM substream to `amdtp_stream_pcm_prepare()`.
- Dependencies: ALSA PCM hw-rule APIs, `amdtp_domain_*`, `amdtp_motu_add_pcm_hw_constraints()`, protocol helpers for current clock source/rate, and `snd_motu_stream_*` resource/session management.
- Integration role: Sits above `motu-stream.c`; enforces current-clock constraints when clock is externally sourced or a stream is already reserved, so multiple substreams share one hardware session safely.
- Risks: `capture_prepare()` returns `0` even if `snd_motu_stream_start_duplex()` fails, unlike playback path which returns `err`; channel/rate bitmasks rely on `pcm_chunks[mode]` being pre-cached correctly; substream counter correctness depends on ALSA state transitions.
- Study notes: Clock-source policy is central here: external/SPH clocks pin sample rate and may also pin period/buffer sizes to the already-running domain settings.
