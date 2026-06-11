# Research: sources/bpf-next/sound/isa/sb/sb8_midi.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb8_midi.c`
Purpose: rawmidi support for legacy SB DSP MIDI/UART modes, including timer-driven output for chips without full duplex UART behavior.

Important symbols/config:
- `snd_sb8dsp_midi_interrupt()` drains up to 64 input bytes and delivers them when `SB_OPEN_MIDI_INPUT_TRIGGER` is set.
- Separate open/close/trigger handlers manage input and output substreams and reuse `chip->open` as the concurrency gate.
- Output path uses `snd_sb8dsp_midi_output_write()` plus `midi_timer` to poll transmit readiness and push bytes.
- Duplex support is exposed only for `hardware >= SB_HW_20`.

Dependencies/integration:
- `snd_sb8dsp_midi()` creates the ALSA rawmidi device and is called from `sb8.c`.
- Uses DSP reset/command helpers from common SB code and timer helpers from the kernel.
- Shares the card IRQ with PCM; top-level dispatcher in `sb8.c` decides which interrupt routine runs.

Risks/study notes:
- Output uses polling/timer scheduling rather than interrupt-driven TX; latency and CPU behavior are hardware-dependent.
- Open-state validation is encoded as bitmask exceptions (`valid_open_flags`); subtle mistakes there would allow conflicting modes.
- For pre-2.0 hardware, enabling/disabling input trigger sends the same DSP command both ways, reflecting quirky hardware semantics.
