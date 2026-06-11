# Research: sources/bpf-next/sound/pci/echoaudio/indigodj.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigodj.c`
- Card-definition unit for Indigo DJ, exposing a 4-output vmixer-capable playback-only variant.
- Important symbols/config: 4 output busses, Indigo-family feature macros, firmware table, PCI ID `0x00B0`, PCM `channels_max = 4`.
- Dependencies: includes `indigodj_dsp.c`, shared Echo DSP code, and `echoaudio.c`.
- Integration role: binds Indigo DJ hardware identity to the shared implementation pattern.
- Risks: same inclusion/macro coupling as the other Echo board translation units.
- Study notes: mostly identical to `indigo.c` except bus counts and firmware name.
