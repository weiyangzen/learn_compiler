# Research: sources/bpf-next/sound/pci/echoaudio/mia_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/mia_dsp.c`
- Mia-specific DSP hooks. It initializes optional MIDI support, supports internal/S/PDIF input clocks, handles vmixer routing, updates flags, and toggles professional S/PDIF mode.
- Important symbols: `init_hw()`, `detect_input_clocks()`, `set_sample_rate()`, `set_input_clock()`, `set_vmixer_gain()`, `update_vmixer_level()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic Echo DSP helpers, `MIA_*` control constants, SPDIF detect bits, and MIDI flag constants.
- Integration role: board policy layer for the shared Echo core.
- Risks: `set_sample_rate()` folds clock source into the control register; changing `input_clock` rewrites the whole rate state. Rate validation is a fixed switch and will reject anything outside listed values even though `mia.c` advertises `rate_min = 8000`.
- Study notes: the visible `rate_min = 8000` vs accepted rates starting at 32000 is an important discrepancy to verify elsewhere in the full driver stack.
