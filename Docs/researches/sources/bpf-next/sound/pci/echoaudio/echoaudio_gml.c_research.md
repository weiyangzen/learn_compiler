# Research: sources/bpf-next/sound/pci/echoaudio/echoaudio_gml.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_gml.c`
- Shared control path for Gina24/Layla24/Mona “GML” style hardware. It handles ASIC status checks, control-register writes, digital-input automute, digital-mode transitions, and S/PDIF professional/consumer formatting.
- Important symbols: `check_asic_status()`, `write_control_reg()`, `set_input_auto_mute()`, `set_digital_mode()`, `set_professional_spdif()`.
- Dependencies: generic DSP helpers from `echoaudio_dsp.c`, GML bit definitions from `echoaudio_dsp.h`, and per-card hook `dsp_set_digital_mode()`. `set_digital_mode()` also depends on monitor/input/output gain setters to repopulate DSP state after ADAT mode changes.
- Integration role: included by GML-family card translation units to centralize shared control-register protocol while letting each board customize clocking and ASIC switching.
- Risks: `set_digital_mode()` requires all pipes closed and may rewrite multiple gain domains under `chip->lock`; failures mid-transition could leave DSP state partially refreshed. `write_control_reg()` only emits when the cached comm-page value changes unless `force` is set, so stale cache would suppress hardware updates.
- Study notes: this file is the best entry point for “mode switch” behavior; compare it with card-local `dsp_set_digital_mode()` implementations to see what is generic vs board-specific.
