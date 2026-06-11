# Research: sources/bpf-next/sound/pci/echoaudio/echoaudio_3g.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_3g.c`
- Purpose: shared low-level support for 3G-family Echoaudio cards: ASIC load/test, digital mode changes, clock detection/selection, SPDIF control-bit programming, and sample-rate control.
- Important symbols/config: `check_asic_status()`, `write_control_reg()`, `set_digital_mode()`, `set_spdif_bits()`, `set_professional_spdif()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`.
- Dependencies/integration: used by `echo3g_dsp.c` and the generic core; operates through DSP comm-page registers and shared handshake/vector helpers.
- Risks/study notes: many operations require all pipes closed or force internal clock fallback; ADAT vs SPDIF mode alters valid clocks and sample-rate limits; control register bit-twiddling is dense and firmware-contract-sensitive.
