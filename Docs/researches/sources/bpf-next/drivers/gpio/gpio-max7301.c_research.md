# Research: sources/bpf-next/drivers/gpio/gpio-max7301.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max7301.c`
- Purpose: SPI transport wrapper for the generic MAX730x expander core.
- Important symbols/configuration: SPI operations use 16-bit words, with reads done via two-transfer `spi_write_then_read()` sequences and writes as single 16-bit commands; probe forces `bits_per_word = 16`.
- Dependencies/integration: SPI driver `max7301`; generic state machine and gpiochip registration are delegated to `__max730x_probe()`.
- Risks/study notes: correct SPI controller support for 16-bit words is mandatory; protocol comments document the device timing/transfer framing and are central for debugging bus captures.
