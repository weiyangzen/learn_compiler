# Research: sources/bpf-next/sound/pci/ice1712/phase.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/phase.c`
- Combined board support for Terratec PHASE 22, PHASE 28, and TS22. Phase22 is mostly a thin AK4524 configuration layer; Phase28 adds a much larger custom WM8770 SPI implementation with cached mixer state, per-channel DAC controls, digital attenuation, deemphasis, and ADC oversampling.
- Important symbols are `akm_phase22` / `akm_phase22_priv` for Phase22 wiring, `struct phase28_spec`, the WM register definitions, `phase28_spi_write()`, `wm_get()` / `wm_put()`, and the control handlers for master/per-channel volume and mute. The `wm_vol[]` lookup table converts linear UI values into WM8770’s logarithmic attenuation model.
- Integration is through `phase22_init()` / `phase28_init()` plus corresponding `build_controls` hooks in `snd_vt1724_phase_cards[]`. Phase28 stores codec state in `ice->akm[0].images[]`, reusing the generic AKM image buffer as a convenient register cache even though the codec is a Wolfson part.
- Risks/study notes: there is a lot of manual GPIO bit-banging and cached state with no hardware readback, so suspend/resume or concurrent access bugs would be board-specific and subtle. Phase28 control code is the interesting part; Phase22 is mostly generic AKM configuration plus EEPROM data.
