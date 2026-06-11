# Research: sources/bpf-next/sound/firewire/fireface/ff-stream.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-stream.c`
- Purpose: Generic duplex stream/resource lifecycle for Fireface, parameterized by protocol callbacks.
- Important symbols/configuration: `snd_ff_stream_get_multiplier_mode()` maps CIP sample-frequency codes to low/mid/high bandwidth modes. `finish_session()` always disables packet fetching after protocol `finish_session()`.
- Dependencies/integration: Uses `amdtp_ff_init()`/`amdtp_ff_set_parameters()`, `fw_iso_resources_*()`, `amdtp_domain_*()`, and protocol hooks for clock/resource/session/fetching operations. Called from PCM and MIDI paths.
- Risks: `snd_ff_stream_update_duplex()` aborts PCM streams on bus reset instead of transparently re-establishing them; clients must recover. Start logic assumes RX stream as the indicator for whether the duplex engine is active.
- Study notes: Compared with Digi, Fireface splits more hardware-specific behavior into `protocol` ops, leaving this file as a reusable state machine.
