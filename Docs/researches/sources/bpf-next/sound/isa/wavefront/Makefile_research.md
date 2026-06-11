# Research: sources/bpf-next/sound/isa/wavefront/Makefile

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/wavefront/Makefile`
Purpose: Kbuild fragment for the ISA Wavefront driver.

Important symbols/config:
- Builds `snd-wavefront` from `wavefront.o`, `wavefront_fx.o`, `wavefront_synth.o`, and `wavefront_midi.o`.
- Exposes the module when `CONFIG_SND_WAVEFRONT` is enabled.

Dependencies/integration:
- This is the aggregation point showing the card driver is split across card-level logic, FX processor support, synth support, and MIDI support.

Risks/study notes:
- `wavefront_synth.o` is referenced but not part of the provided subset, so visible integration here is only partial.
