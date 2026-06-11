# Research: sources/bpf-next/sound/pci/ice1712/aureon.c

Source group: `group-004247-63c5f41f54ad`
Grouped report: `Docs/researches/groups/group-004247-63c5f41f54ad_research.md`

## `sources/bpf-next/sound/pci/ice1712/aureon.c`
- Large VT1724 board backend for Terratec Aureon and Audiotrak Prodigy variants; it owns nonstandard GPIO/SPI/I2C/AC97 control paths, codec reset/init, board EEPROM templates, mixer construction, and PM resume glue.
- `struct aureon_spec` is the private software shadow: cached STAC9744 AC97 registers, CS8415 mux state, WM8770 master/per-DAC volume state, and PCA9554 output state. The file reuses `ice->akm[0].images[]` as a WM8770 register cache.
- Low-level buses are all manual: `aureon_pca9554_write()` bit-bangs PCA9554, `aureon_ac97_*()` talks to a Xilinx-mediated STAC9744 path, and `aureon_spi_*()` handles WM8770 and CS8415. Higher layers build extensive ALSA controls for DAC attenuation/mutes, ADC source/gain, AC97 passthrough controls, S/PDIF receiver state, headphone amp, deemphasis, and oversampling.
- Key risks/study notes: many reads are from software shadow rather than hardware (`aureon_ac97_read()`, `wm_get()`), so external state changes are invisible; board behavior is branchy across Sky/Space/Universe/Prodigy/LT/XT; `aureon_get_headphone_amp()` always checks `AUREON_HP_SEL` even though LT/XT writes use `PRODIGY_HP_SEL`, which looks inconsistent.
