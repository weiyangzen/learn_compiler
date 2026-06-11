# Research: sources/bpf-next/sound/pci/echoaudio/gina24.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/gina24.c`
- Card-definition unit for Gina24. It advertises ASIC presence, nominal-level support, digital mode switching, ADAT support, stereo big-endian 32-bit capability, and firmware variants for both 56301 and 56361 DSPs.
- Important symbols/config: `ECHOCARD_HAS_ASIC`, `ECHOCARD_HAS_INPUT_NOMINAL_LEVEL`, `ECHOCARD_HAS_OUTPUT_NOMINAL_LEVEL`, `ECHOCARD_HAS_DIGITAL_IN_AUTOMUTE`, `ECHOCARD_HAS_DIGITAL_MODE_SWITCH`, `ECHOCARD_HAS_ADAT 6`; firmware IDs `FW_*`; `snd_echo_ids[]`; `pcm_hardware_skel`.
- Dependencies: includes `gina24_dsp.c`, `echoaudio_dsp.c`, `echoaudio_gml.c`, `echoaudio.c`.
- Integration role: defines the compile-time feature surface and firmware inventory for Gina24 variants.
- Risks: multiple DSP/ASIC firmware permutations mean board identification must be correct; wrong `device_id` picks wrong firmware and wrong supported digital modes.
- Study notes: use this file to map PCI IDs to firmware choices before reading `gina24_dsp.c`.
