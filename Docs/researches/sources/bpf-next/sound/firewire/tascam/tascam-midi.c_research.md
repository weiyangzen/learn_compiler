# Research: sources/bpf-next/sound/firewire/tascam/tascam-midi.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam-midi.c`
- Purpose: ALSA rawmidi frontend for TASCAM devices using asynchronous FireWire transactions for output and in-stream received messages for input.
- Important symbols: playback open initializes `snd_fw_async_midi_port`; drain waits for async port completion; capture trigger stores receiving substream pointers; playback trigger starts async port worker.
- Dependencies: `snd_fw_async_midi_port_*` helpers from `tascam-transaction.c`, rawmidi API, and `tx_midi_substreams[]` used by the async receive handler.
- Integration role: Bridges ALSA MIDI to the driver’s FireWire async transaction layer.
- Risks: Playback trigger only starts the worker on `up`; no explicit stop path beyond drain/close state changes. Correctness depends on `snd_fw_async_midi_port_finish()` on drain/close usage.
- Study notes: Port counts come directly from model spec and include only hardware ports in naming/comments.
