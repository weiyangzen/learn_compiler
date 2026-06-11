# Research: sources/bpf-next/sound/firewire/fireface/ff-midi.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff-midi.c`
- Purpose: ALSA rawmidi front-end for Fireface MIDI ports.
- Important symbols/configuration: Capture open/close are no-ops; playback open initializes per-port SysEx/error state and stores the substream in `rx_midi_substreams`. Trigger handlers wire ALSA substreams to async TX/RX work state.
- Dependencies/integration: Works with `ff-transaction.c` async request machinery and protocol `fill_midi_msg()`/`handle_msg()` implementations. Port counts come from `ff->spec`.
- Risks: Naming is slightly counterintuitive: `tx_midi_substreams` are fed by incoming device messages, while `rx_midi_substreams` drive outbound async writes. Understanding direction requires following transaction code, not variable names alone.
- Study notes: Playback close cancels queued work synchronously to avoid use-after-free on substreams.
