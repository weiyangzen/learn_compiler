# Research: sources/bpf-next/sound/isa/sb/sb8.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb8.c`
Purpose: top-level ALSA driver for SB1.x/SB2.x/SB Pro ISA boards and compatibles.

Important symbols/config:
- Module params are simpler than SB16: `port`, `irq`, `dma8`, plus `index/id/enable`.
- `struct snd_sb8` holds FM reservation and `struct snd_sb *chip`.
- `snd_sb8_interrupt()` dispatches to PCM or MIDI interrupt handler depending on `chip->open & SB_OPEN_PCM`.
- `snd_sb8_probe()` creates the SB DSP instance, rejects detected SB16-class hardware, then wires PCM, mixer, OPL, MIDI, and registers the card.

Dependencies/integration:
- Uses `snd_sbdsp_create`, `snd_sb8dsp_pcm`, `snd_sbmixer_new`, `snd_opl3_create`, `snd_sb8dsp_midi`.
- Auto-probes legacy base ports if `port` is auto, but requires explicit IRQ and DMA.
- PM only resets DSP and restores mixer state.

Risks/study notes:
- Probe will deliberately fail on newer chips and suggests other drivers; that compatibility split is enforced at runtime, not Kconfig.
- FM port `0x388` is always reserved to avoid conflicts even if OPL creation later fails.
- Shared interrupt dispatch is mode-based rather than status-based, so correct `chip->open` bookkeeping matters.
