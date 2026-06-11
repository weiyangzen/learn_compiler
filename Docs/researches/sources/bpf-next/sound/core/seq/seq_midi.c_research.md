# Research: sources/bpf-next/sound/core/seq/seq_midi.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_midi.c`
- Purpose: generic ALSA sequencer-to-rawmidi bridge for hardware MIDI synth/rawmidi devices, exposing each rawmidi subdevice as a sequencer port.
- Important symbols/configuration: module params `output_buffer_size` and `input_buffer_size`; `struct seq_midisynth`; input callback `snd_midi_input_event()`; output path `event_process_midi()`; probe/remove via `snd_seq_midisynth_probe()` / `snd_seq_midisynth_remove()`.
- Dependencies: rawmidi core, sequencer kernel client APIs, `snd_midi_event_*` byte/event codec, sequencer device bus (`module_snd_seq_driver`).
- Integration role: creates one sequencer client per sound card, enumerates rawmidi subdevices into ports, opens/closes rawmidi streams on first/last subscription/use, and dispatches MIDI bytes as sequencer events or vice versa.
- Risks/study notes: probe error handling collapses several failure cases into `-ENOMEM`; a single `snd_midi_event` parser object is shared per port for both input encoding and output decoding, so understanding its state model matters when reasoning about duplex behavior.
