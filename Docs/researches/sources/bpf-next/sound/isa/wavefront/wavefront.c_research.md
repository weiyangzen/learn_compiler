# Research: sources/bpf-next/sound/isa/wavefront/wavefront.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/wavefront/wavefront.c`
Purpose: top-level ALSA driver for Turtle Beach WaveFront-family ISA/PnP boards (Maui, Tropez, Tropez+), combining CS4232/WSS PCM, OPL3, ICS2115 synth/MIDI, and optional FX processor.

Important symbols/config:
- Module params expose separate resources for CS4232 PCM, CS4232 MPU-401, ICS2115 synth, FM, DMA1/2, and whether to use the CS4232 MIDI interface.
- PnP setup in `snd_wavefront_pnp()` maps multiple logical devices: WSS, optional MPU, and synth.
- `snd_wavefront_probe()` creates WSS PCM/timer/mixer, optional OPL3 hwdep, reserves ICS2115 resources/IRQ, creates WaveFront synth hwdep, optional CS4232 MPU, internal/external ICS2115 rawmidi devices, and optional FX hwdep.
- `snd_wavefront_ics2115_interrupt()` multiplexes ICS2115 IRQs between MIDI and internal synth handling.

Dependencies/integration:
- Heavily depends on functions/types from `sound/snd_wavefront.h`, including `snd_wavefront_detect/start`, MIDI helpers, internal interrupt handler, and FX start.
- Uses standard ALSA WSS, OPL3, and MPU-401 components.
- PnP/ISA frontends share a common `snd_wavefront_probe()`.

Risks/study notes:
- The file assumes several behaviors from unseen `wavefront_synth` code; visible IRQ routing depends on `interrupts_are_midi`.
- PnP detection treats failed PnP config as soft if manual `cs4232_pcm_port` was already supplied.
- Longname assembly is incremental and includes PCM, optional MPU, and synth resources; useful for quick runtime inspection.
