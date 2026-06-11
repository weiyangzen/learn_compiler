# Research: sources/bpf-next/sound/pci/echoaudio/layla20_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/layla20_dsp.c`
- Layla20-specific DSP layer with external ASIC support, multiple input/output clock sources, MIDI-capable hardware init, continuous sample-rate setting, input gain scaling, and S/PDIF flag control.
- Important symbols: `init_hw()`, `detect_input_clocks()`, `check_asic_status()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `set_output_clock()`, `set_input_gain()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic DSP primitives, Layla20 clock constants, ASIC loader, `midi.c` via `has_midi`, and flags/constants from `echoaudio_dsp.h`.
- Integration role: board-specific policy for the generic DSP engine, especially around external-box ASIC handling.
- Risks: `check_asic_status()` uses a “3 successes out of 5” heuristic because hardware is flaky; this encodes known nondeterminism. `set_input_clock()` and `set_sample_rate()` call `send_vector()` without checking the return value in some paths.
- Study notes: this file documents the older clock model well; compare its `input_clock` and `output_clock` handling with GML cards’ control-register approach.
