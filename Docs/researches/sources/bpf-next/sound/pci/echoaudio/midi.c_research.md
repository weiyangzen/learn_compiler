# Research: sources/bpf-next/sound/pci/echoaudio/midi.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/midi.c`
- Shared low-level/rawmidi implementation for Echo cards with MIDI. It toggles MIDI input via DSP flags, writes MIDI output into the comm page, parses MIDI time-code timestamp insertions, services MIDI IRQ data, and wires ALSA rawmidi callbacks.
- Important symbols: `enable_midi_input()`, `write_midi()`, `mtc_process_data()`, `midi_service_irq()`, `snd_echo_midi_*` open/close/trigger helpers, `snd_echo_midi_create()`.
- Dependencies: generic Echo DSP handshake/vector functions, MIDI-related comm-page fields, ALSA rawmidi API, kernel timers, and `chip->lock`.
- Integration role: included only by MIDI-capable board units; `service_irq()` in `echoaudio_dsp.c` calls `midi_service_irq()` when enabled.
- Risks: output flow is timer-polled rather than interrupt-driven and uses heuristic resend delays when the DSP FIFO is full. `write_midi()` returns `0` when HF4 is not set, which is not an error but requires caller retry logic. MTC timestamp bytes are stripped by a small state machine; parser bugs would corrupt the MIDI stream.
- Study notes: the timer callback `snd_echo_midi_output_write()` is the key runtime path; read it together with `write_midi()`.
