# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-stream.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-stream.c`
- Purpose: Main OXFW stream/control backend: discovers stream formats, configures AV/C/CMP connections, initializes AMDTP AM824 streams, and handles duplex start/stop and lock state.
- Important symbols: rate tables `oxfw_rate_table[]`/`avc_stream_rate_table[]`; `set_stream_format()`, `keep_resources()`, `snd_oxfw_stream_reserve_duplex()`, `snd_oxfw_stream_start_duplex()`, `snd_oxfw_stream_discover()`, `snd_oxfw_stream_parse_format()`.
- Dependencies: AV/C commands from `oxfw-command.c`, CMP connections, AMDTP AM824, stream-format arrays, and quirk flags from `oxfw.h`.
- Integration role: Core of the OXFW driver; all PCM/MIDI behavior rests on discovered or assumed AV/C formats and the resulting CMP/AMDTP setup.
- Risks: Many quirk-dependent branches alter transport semantics (`CIP_UNAWARE_SYT`, blocking mode, wrong DBS, DBC interpretation); `assume_stream_formats()` fabricates formats when LIST is unsupported, which is pragmatic but lossy.
- Study notes: The parser only supports AM824 compound formats containing PCM and MIDI; unsupported stream-content types are rejected early with `-ENXIO`.
