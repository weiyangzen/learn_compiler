# Research: sources/bpf-next/sound/isa/wavefront/wavefront_midi.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/wavefront/wavefront_midi.c`
Purpose: low-level MIDI driver for the ICS2115 UART-like interface, including “Virtual MIDI” multiplexing between internal synth and external MIDI buses.

Important symbols/config:
- Core state lives in `snd_wavefront_midi_t`: per-MPU substreams/mode bits, timer, virtual-mode flags, and selected input/output MPU.
- `snd_wavefront_midi_output_write()` is the main scheduler: it drains one bus, emits switch bytes (`WF_INTERNAL_SWITCH` / `WF_EXTERNAL_SWITCH`) if needed, then services the other.
- Open/close/trigger handlers update per-bus mode bits (`MPU401_MODE_*`) and substream pointers.
- `snd_wavefront_midi_start()` puts the hardware into UART mode, enables synth routing, toggles virtual MIDI off/on, and marks interrupts as MIDI-owned.

Dependencies/integration:
- Called from `wavefront.c` via `snd_wavefront_new_midi()` and IRQ dispatch.
- Relies on WaveFront command helpers/constants from `sound/snd_wavefront.h`, especially `snd_wavefront_cmd`, `WFC_VMIDI_ON/OFF`, `WFC_MISYNTH_ON`.
- Uses rawmidi timer-based output rather than interrupt-driven TX completion.

Risks/study notes:
- Several paths use large busy loops with comments admitting “no hard timing loops allowed”; this is latency-sensitive legacy code.
- Virtual MIDI routing is stateful and byte-stream encoded, so dropped switch bytes can misattribute traffic to the wrong bus.
- In the MIDI interrupt handler, the `WF_INTERNAL_SWITCH` case assigns `substream = midi->substream_output[internal_mpu]`; given surrounding logic, that line is worth extra scrutiny during review.
- Timer lifecycle is reference-count-like via `istimer`; output trigger correctness depends on balanced increments/decrements.
