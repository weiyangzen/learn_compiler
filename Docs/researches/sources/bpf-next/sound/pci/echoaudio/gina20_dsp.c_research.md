# Research: sources/bpf-next/sound/pci/echoaudio/gina20_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/gina20_dsp.c`
- Gina20-specific DSP policy layer. It initializes hardware state, declares supported clock sources, implements sample-rate and clock switching, input-gain scaling, and S/PDIF flag updates.
- Important symbols: `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()` no-op, `set_sample_rate()`, `set_input_clock()`, `set_input_gain()`, `update_flags()`, `set_professional_spdif()`.
- Dependencies: generic Echo DSP helpers, Gina/Darla constants (`GD_CLOCK_*`, `GD_SPDIF_STATUS_*`, `GL20_INPUT_GAIN_MAGIC_NUMBER`, `DSP_FLAG_PROFESSIONAL_SPDIF`), and clock-detect bits from `echoaudio_dsp.h`.
- Integration role: supplies the card-specific hooks that generic `echoaudio_dsp.c` calls during firmware load, mixer restore, and control handling.
- Risks: `set_input_clock()` calls `send_vector()` without checking its return value. Gina20 encodes input gain with a hardware magic offset, so wrong scaling would distort user-visible mixer semantics. Sample-rate changes reuse cached `clock_state`/`spdif_status`, so state desync would suppress needed updates.
- Study notes: contrast with Gina24 to see the split between simpler “flags + gd_clock_state” hardware and later control-register-based designs.
