# Research: sources/bpf-next/sound/firewire/motu/motu-stream.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-stream.c`
- Purpose: Owns duplex stream/resource/session lifecycle for MOTU devices: parameter setup, FireWire isochronous channel allocation, session register programming, AMDTP domain start/stop, and device lock notifications.
- Important symbols: `keep_resources()` configures AMDTP with `snd_motu_packet_format` and optional MIDI ports; `begin_session()`/`finish_session()` program `ISOC_COMM_CONTROL`; `snd_motu_stream_reserve_duplex()` handles rate changes, frees/reallocates resources, updates packet formats, sizes the replay cache; `snd_motu_stream_start_duplex()` ensures packet format registers, initializes DSP parser, starts domain, waits ready, then enables fetch mode.
- Dependencies: `fw_iso_resources`, `amdtp_domain`, `amdtp_motu_init/set_parameters`, protocol helpers, device spec flags, and the cache structure used by AMDTP replay logic.
- Integration role: Central shared backend used by PCM and MIDI/hwdep layers; it serializes hardware reconfiguration and abstracts protocol-version specifics.
- Risks: Reserve/start logic is stateful and pointer-identity/spec-flag driven; replay cache allocation uses `tx_stream.syt_interval * frames_per_buffer`, so bad stream params propagate into memory sizing; session teardown ignores some write failures.
- Study notes: `ensure_packet_formats()` toggles “exclude differed data chunks” flags when runtime format matches fixed chunks, hinting that hardware has a compact packet mode.
