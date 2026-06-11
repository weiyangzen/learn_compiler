# Research: sources/bpf-next/drivers/staging/iio/adc/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/adc/Kconfig`
- Purpose: defines staging ADC/temp-sensor support for AD7816/17/18.
- Key symbols/config: `CONFIG_AD7816` tristate; depends on `SPI` and `GPIOLIB || COMPILE_TEST`.
- Dependencies/integration: exposes the driver under the ADC submenu.
- Risks/study notes: single-symbol submenu.
