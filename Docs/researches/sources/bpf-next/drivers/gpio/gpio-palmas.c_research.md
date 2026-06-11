# Research: sources/bpf-next/drivers/gpio/gpio-palmas.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-palmas.c`
GPIO child driver for TI Palmas-family PMICs, exposing either 8 or 16 GPIOs depending on `palmas_device_data` selected from OF match data. It uses the Palmas MFD register helpers (`palmas_read()`, `palmas_write()`, `palmas_update_bits()`), splits the register bank into low/high halves with `gpio16 = offset / 8`, and maps GPIO IRQs through `palmas_irq_get_virq()`. Integration is simple platform-child gpiolib registration, but the visible code has a likely bank-selection bug: `palmas_gpio_output()` normalizes `offset %= 8` before calling `palmas_gpio_set()`, so GPIOs 8-15 can be written through the wrong output-bank registers.
