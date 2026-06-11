# Research: sources/bpf-next/sound/firewire/digi00x/amdtp-dot.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/digi00x/amdtp-dot.c`
Purpose: AMDTP backend for Digi 002/003 “double-oh-three” audio/MIDI transport, including payload encode/decode and protocol parameterization.

Important symbols/configuration: `struct amdtp_dot`, scramble helpers `dot_scrt()`/`dot_encode_step()`, `amdtp_dot_set_parameters()`, PCM read/write helpers, MIDI rate limiting, `process_{ir,it}_ctx_payloads()`, and `amdtp_dot_init()/reset()`. Dependencies/integration: built on generic `amdtp_stream`; exposes custom format/CIP settings (`CIP_NONBLOCKING | CIP_UNAWARE_SYT`) and is triggered by Digi00x stream/MIDI/PCM code. Risks/study notes: the proprietary scramble algorithm and MIDI port encoding are the hard parts; incorrect state reset or port mapping would corrupt data silently.
