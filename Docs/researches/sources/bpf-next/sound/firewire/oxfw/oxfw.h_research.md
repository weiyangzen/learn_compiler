# Research: sources/bpf-next/sound/firewire/oxfw/oxfw.h

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw.h`
- Purpose: Shared declarations for OXFW driver modules.
- Important symbols: quirk bitmask enum `snd_oxfw_quirk`; `struct snd_oxfw` with stream-format caches, CMP connections, lock state, and `void *spec`; AV/C helper prototypes and stream management APIs; `struct snd_oxfw_stream_formation`.
- Dependencies: ALSA, FireWire, FCP, packets buffer, ISO resources, AM824, CMP.
- Integration role: Internal ABI for OXFW compilation units; quirk flags steer packetization, format discovery, and extra device-specific control layers.
- Risks: `spec` is typeless and overloaded; `tx_stream_formats`/`rx_stream_formats` are fixed-size arrays with NULL termination assumptions across the codebase.
- Study notes: `SND_OXFW_STREAM_FORMAT_ENTRIES` is an arbitrary cap used both for discovery and hw-constraint derivation.
