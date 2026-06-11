# Research: sources/bpf-next/drivers/gpio/gpio-max730x.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max730x.c`
- Purpose: shared GPIO expander core for MAX7300/MAX7301, implementing direction, get/set, register caching, and initial configuration.
- Important symbols/configuration: first 4 hardware pins are skipped, so logical offsets are shifted by `+4`; `port_config[]` caches 2-bit per-pin mode fields; `input_pullup_active` decides between pull-up/no-pull input mode; `__max7301_set()` caches output levels in `out_level`.
- Dependencies/integration: exported `__max730x_probe()` and `__max730x_remove()` are consumed by I2C and SPI wrappers; optional platform data supplies base number and pull-up bitmap.
- Risks/study notes: initialization writes all ports as inputs, using cached `0xAA` register images to avoid illegal zero values per datasheet; there is no IRQ implementation despite device capability mention in file comment; output readback is software-cached, not hardware-read.
