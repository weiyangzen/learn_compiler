# Research: sources/bpf-next/drivers/spi/spi-lm70llp.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-lm70llp.c`
Very hardware-specific SPI bitbang host for the LM70 evaluation board over a parallel port, built around `spi_bitbang`, parport callbacks, and creation of a child SPI device with modalias `"lm70"`. Important symbols are the pin definitions (`SIO`, `nCS`, `SCLK`), inverted `getmiso()` semantics, and attach/detach flow through a singleton global `lm70llp`; the visible risks are the global single-instance design, the unimplemented `setmosi()` FIXME, and reliance on fixed external wiring/power-up behavior rather than probing.
