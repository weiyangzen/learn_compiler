# Research: sources/bpf-next/drivers/mfd/at91-usart.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/at91-usart.c`
- Purpose: tiny MFD selector that instantiates either SPI or serial child driver for an AT91 USART block depending on firmware property.
- Important symbols: `at91_usart_mode_probe()`, `at91_usart_spi_subdev`, `at91_usart_serial_subdev`, property `atmel,usart-mode`.
- Dependencies/config: platform device with DT compatible for AT91 USART; mode constants from `dt-bindings/mfd/at91-usart.h`.
- Integration role: reads the mode property, chooses one child cell, and registers it with `devm_mfd_add_devices()`.
- Risks: defaults silently to serial mode if property is missing; no validation beyond enum range.
- Study notes: this is a mode-demux wrapper, not a hardware-management core.
