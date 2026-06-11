# Research: sources/bpf-next/sound/pci/echoaudio/mona.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/mona.c`
- Card-definition unit for Mona. It enables ASIC, monitor, digital mode switching, ADAT, and multiple DSP/ASIC firmware combinations for 56301 vs 56361 boards.
- Important symbols/config: firmware IDs `FW_MONA_*`, PCI IDs across revisions 0-2 and both DSP generations, PCM capabilities up to 8 channels / 96 kHz.
- Dependencies: includes `mona_dsp.c`, shared Echo DSP core, shared GML code, and `echoaudio.c`.
- Integration role: selects the Mona-specific policy implementation and firmware inventory.
- Risks: startup depends on correct pairing of DSP generation with matching PCI-card ASIC image and shared external-box ASIC.
- Study notes: Mona is the GML-family card with ASIC switching tied to double-speed operation; that logic lives in `mona_dsp.c`.
