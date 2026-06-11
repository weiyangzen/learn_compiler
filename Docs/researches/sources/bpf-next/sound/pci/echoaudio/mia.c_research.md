# Research: sources/bpf-next/sound/pci/echoaudio/mia.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/mia.c`
- Card-definition unit for Mia. It enables monitor, nominal levels, vmixer, digital I/O, MIDI on some revisions, and line-out gain support.
- Important symbols/config: `ECHOCARD_HAS_VMIXER`, `ECHOCARD_HAS_LINE_OUT_GAIN`, `MIA_MIDI_REV` gating in the DSP file, firmware `mia_dsp.fw`, PCI IDs for rev 0/1.
- Dependencies: includes `mia_dsp.c`, shared Echo DSP code, `echoaudio.c`, and `midi.c`.
- Integration role: configures a no-ASIC Echo24-family card with optional MIDI.
- Risks: MIDI capability depends on subdevice low nibble, not just the main PCI ID.
- Study notes: compare with Indigo; they share MIA-style clock constants but Mia also exposes digital input clocking and MIDI.
