# Research: sources/bpf-next/sound/pci/echoaudio/indigodj_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/indigodj_dsp.c`
- Indigo DJ-specific DSP hooks; functionally almost identical to `indigo_dsp.c` but sized for the DJ card.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`.
- Dependencies: generic Echo DSP helpers and `MIA_*` control-register constants.
- Integration role: supplies card hooks with DJ-specific device/subdevice validation and firmware ID.
- Risks: duplicated logic across Indigo-family files means bug fixes likely need synchronized edits in several places.
- Study notes: worth diffing against `indigo_dsp.c` to separate true hardware differences from copy-paste reuse.
