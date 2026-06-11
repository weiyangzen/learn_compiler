# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_stream.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_stream.c`
- Purpose: Duplex streaming/CMP connection manager for Fireworks devices.
- Important symbols/configuration: Initializes separate CMP connections for TX (`CMP_OUTPUT`) and RX (`CMP_INPUT`) plus AM824 streams. Several Fireworks-specific TX quirks are set on `efw->tx_stream.flags`, including `CIP_EMPTY_WITH_TAG0`, `CIP_DBC_IS_END_EVENT`, `CIP_SKIP_DBC_ZERO_CHECK`, and model/firmware-specific `CIP_UNALIGHED_DBC` / `CIP_WRONG_DBS`.
- Dependencies/integration: Uses CMP connection helpers, `amdtp_am824_*()`, command helpers to set transport mode and sampling rate, and ALSA PCM/MIDI clients through `substreams_counter`.
- Risks: `check_connection_used_by_others()` explicitly rejects external ownership of CMP resources, so coexistence with FFADO/JACK users is limited. Firmware-quirk flags are critical for packet validation; wrong identification would destabilize streaming.
- Study notes: This is the most protocol-heavy stream engine among the files shown because it must manage both Fireworks command control and CMP bus connections.
