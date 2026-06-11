# Research: sources/bpf-next/drivers/gpio/gpio-xra1403.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xra1403.c`
- Purpose: SPI/regmap GPIO expander driver for the 16-bit Exar XRA1403.
- Important symbols/config: paired 8-bit register banks are addressed by `to_reg(base, offset)`; direction lives in `XRA_GCR`, output in `XRA_OCR`, state in `XRA_GSR`.
- Dependencies: SPI, regmap with 7 register bits plus 1 pad bit, optional reset GPIO, gpiolib debugfs support.
- Integration role: probe optionally deasserts reset via `reset-gpios`, initializes regmap, fills a 16-line sleeping gpiochip, and registers it.
- Risks/study notes: no IRQ support despite hardware interrupt registers being defined; debugfs dumps nearly the whole device register space, useful for bring-up; reset GPIO acquisition failure only warns, so the chip may remain in reset if board wiring/configuration is wrong.
