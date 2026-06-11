# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-midi.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-midi.c`
- Purpose: ALSA rawmidi frontend for OXFW devices using AMDTP AM824 MIDI multiplexing inside the shared duplex streams.
- Important symbols: open handlers reserve/start duplex streams and bump `substreams_count`; trigger handlers call `amdtp_am824_midi_trigger()` on tx/rx streams; `snd_oxfw_create_midi()` sizes ports from discovered formation data and names substreams.
- Dependencies: `snd_oxfw_stream_*`, rawmidi APIs, and AM824 MIDI trigger helpers.
- Integration role: Shares the same transport/session as PCM, so MIDI open can start the duplex stream even without active PCM.
- Risks: Playback open increments `substreams_count` but does not decrement it if `snd_oxfw_stream_start_duplex()` fails after successful reserve; lock release paths depend on open failure handling being exact.
- Study notes: Unlike PCM, MIDI reserves a stream direction explicitly (`tx_stream` for capture, `rx_stream` for playback) because format changes are direction-sensitive.
