# Research: sources/bpf-next/sound/pci/ice1712/pontis.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/pontis.c`
- Board support for Pontis MS300 with WM8776 over I2C and CS8416 over GPIO-SPI. It provides DAC/ADC gain controls, ADC input selection, analog bypass, output swap, S/PDIF input-source selection, raw GPIO card controls, and procfs codec register dumps.
- Key symbols are `wm_get()` / `wm_put()`, SPI helpers for the CS8416 (`spi_write`, `spi_read`), mixer handlers such as `wm_dac_vol_*`, `wm_adc_mux_*`, `cs_source_*`, and the proc initializers `wm_proc_init()` / `cs_proc_init()`. `ice->gpio.saved[0]` is repurposed as software state for the active S/PDIF source.
- Integration is through `pontis_init()` setting `ice->vt1720`, codec counts, initial WM8776/CS8416 register programming, and the EEPROM override in `snd_vt1720_pontis_cards[]`. The file relies on the generic driver’s GPIO helper state (`write_mask`, `direction`) and I2C helper functions.
- Risks/study notes: procfs write access to WM registers is intentionally powerful, GPIO mask/direction controls mostly edit cached policy rather than immediately reprogramming hardware, and GPIO bits 4-7 are reserved for CS8416 signaling and must stay filtered. This file is a good example of a board using both I2C and custom SPI atop the generic VT1724 transport helpers.
