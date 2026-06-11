# Research: sources/bpf-next/sound/pci/echoaudio/indigodjx.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigodjx.c`
- Card-definition unit for Indigo DJx. It uses the newer Indigo Express helper and exposes 64 kHz in PCM rates.
- Important symbols/config: firmware `indigo_djx_dsp.fw`, PCI ID `0x00E0`, `channels_max = 4`, includes both `indigodjx_dsp.c` and `indigo_express_dsp.c`.
- Dependencies: same ALSA/Echo headers as sibling cards.
- Integration role: thin board wrapper that combines a tiny local init file with the shared Express DSP implementation.
- Risks: correctness depends on the include order; `indigodjx_dsp.c` only declares/inits, while `indigo_express_dsp.c` provides the rest.
- Study notes: this file shows the project’s “compose by multiple includes” pattern most clearly.
