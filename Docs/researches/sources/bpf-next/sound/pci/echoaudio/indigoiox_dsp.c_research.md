# Research: sources/bpf-next/sound/pci/echoaudio/indigoiox_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigoiox_dsp.c`
- Minimal IOx-local layer for subdevice validation, comm-page init, firmware selection, and default mixer setup.
- Important symbols: `init_hw()`, `set_mixer_defaults()`.
- Dependencies: depends on `indigo_express_dsp.c` for actual sample-rate/vmixer/clock functions.
- Integration role: identity shim for the shared Express implementation.
- Risks: incomplete in isolation; all interesting runtime behavior is elsewhere.
- Study notes: another example of this driver family separating “board ID + firmware name” from “common DSP control code.”
