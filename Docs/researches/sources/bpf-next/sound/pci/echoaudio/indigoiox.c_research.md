# Research: sources/bpf-next/sound/pci/echoaudio/indigoiox.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigoiox.c`
- Card-definition unit for Indigo IOx, the newer Express-style Indigo IO variant.
- Important symbols/config: firmware `indigo_iox_dsp.fw`, PCI ID `0x00D0`, monitor + vmixer features, PCM rates include 64 kHz.
- Dependencies: includes `indigoiox_dsp.c`, `indigo_express_dsp.c`, shared Echo DSP code, `echoaudio.c`.
- Integration role: board wrapper selecting the shared Express DSP implementation for IOx hardware.
- Risks: same include-order sensitivity as `indigodjx.c`.
- Study notes: topology matches `indigoio.c`; runtime behavior differences live in the Express helper.
