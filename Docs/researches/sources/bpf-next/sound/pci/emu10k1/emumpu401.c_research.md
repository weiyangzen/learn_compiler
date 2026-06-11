# Research: sources/bpf-next/sound/pci/emu10k1/emumpu401.c

Source group: `group-004245-e9a4215bdb25`
Grouped report: `Docs/researches/groups/group-004245-e9a4215bdb25_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emumpu401.c`
- Purpose: MPU-401 UART MIDI support for EMU10K1-family cards. It provides rawmidi open/close/trigger operations, interrupt-driven RX/TX handling, command/reset sequencing, and Audigy dual-port setup.
- Important symbols/configuration: `EMU10K1_MIDI_MODE_INPUT/OUTPUT` track active directions; `mpu401_{read,write}` abstract the hardware difference between classic EMU10K1 direct port I/O and Audigy indexed register I/O; `snd_emu10k1_midi()` initializes one UART port, while `snd_emu10k1_audigy_midi()` initializes two (`midi` and `midi2`) with separate interrupt bits and register bases.
- Dependencies and integration: uses ALSA rawmidi APIs plus core EMU register helpers and interrupt enable/disable paths defined elsewhere in the driver. `snd_emu10k1_midi_interrupt()` and `snd_emu10k1_midi_interrupt2()` are meant to be called from the main card interrupt handler after it decodes MIDI-related `IPR` bits.
- Behavioral details: open paths set mode bits under `open_lock`, reset the UART, and enter UART mode; output trigger tries to push up to four bytes synchronously before enabling TX interrupts; interrupt handlers separately guard RX and TX sides with `input_lock` and `output_lock`, forward input through `snd_rawmidi_receive()`, and pull output through `snd_rawmidi_transmit()`.
- Risks and study notes: the command path is polling-based and uses tight timeout loops, so failures can stall in busy waits; RX clearing is also polling-based. This file duplicates much of the MIDI logic embedded in `emu10k1x.c`, which is a maintenance risk. For understanding runtime behavior, focus on `do_emu10k1_midi_interrupt()`, `snd_emu10k1_midi_cmd()`, and the two top-level init functions that bind port addresses and interrupt masks.
