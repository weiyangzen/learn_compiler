# Research: sources/bpf-next/sound/pci/ice1712/prodigy_hifi.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/prodigy_hifi.c`
- Multi-board support for Audiotrak Prodigy 7.1 HiFi, Prodigy HD2, and Hercules Fortissimo IV. The 7.1/Fortissimo path combines a WM8776 front/ADC codec over I2C with a WM8766 rear/center/side DAC over SPI; the HD2 path uses an AK4396 stereo DAC over a different SPI-like GPIO wiring.
- Important symbols are `struct prodigy_hifi_spec`, codec register helpers `wm_get()` / `wm_put()` / `wm8766_spi_write()` / `ak4396_write()`, shared master/per-channel volume logic (`wm_set_vol`, `wm8766_set_vol`), the large kcontrol tables, and PM resume helpers that reconstruct codec state after reset.
- Integration is through three separate `chip_init` / `build_controls` entries in `snd_vt1724_prodigy_hifi_cards[]`. The 7.1 path uses the generic driver’s `ice->akm` image buffer as a shadow register store for WM8776, while board init chooses DAC/ADC counts and PM callbacks.
- Risks/study notes: `wm_adc_mux_put()` returns `0` even when it changes hardware, which looks like a visible kcontrol bug; several helpers are duplicated or adapted from `pontis.c`; and the board family mixes three different control transports under one file, so keeping the HiFi and HD2 paths mentally separate is important. The EEPROM arrays and `chip_init` table show the intended board matrix clearly.
