# Research: sources/bpf-next/sound/firewire/fireface/amdtp-ff.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/amdtp-ff.c`
- Purpose: Fireface-specific AMDTP payload formatter/parser for 32-bit PCM over device-specific packet layout.
- Important symbols/configuration: `struct amdtp_ff` stores `pcm_channels`. `amdtp_ff_set_parameters()` sets the channel count and calls generic `amdtp_stream_set_parameters(..., data_channels, 1)`. PCM samples are effectively 24-bit payload in 32-bit words, enforced by `snd_pcm_hw_constraint_msbits(..., 24)`.
- Dependencies/integration: Hooks into the generic AMDTP engine via `amdtp_stream_init()` with `CIP_BLOCKING | CIP_UNAWARE_SYT | CIP_NO_HEADER`. `process_it_ctx_payloads()`/`process_ir_ctx_payloads()` are the runtime callbacks used by Fireface stream management.
- Risks: Read path masks to `0xffffff00`; lowest byte is dropped, so callers must treat the format as 24-bit-in-32-bit. Channel count changes are forbidden while the stream is running.
- Study notes: Playback writes silence explicitly when no PCM substream is attached, keeping packet cadence stable.
