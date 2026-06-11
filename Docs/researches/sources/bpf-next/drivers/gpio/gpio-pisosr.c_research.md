# Research: sources/bpf-next/drivers/gpio/gpio-pisosr.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pisosr.c`
SPI input driver for generic parallel-in/serial-out shift registers, optionally pulsing a `load` GPIO before each read to latch current inputs. `struct pisosr_gpio` carries the SPI device, input buffer, optional `load_gpio`, and mutex; probe sizes the buffer from `ngpios` (default 8) and exposes input-only `get`/`get_multiple` callbacks. Integration is simple SPI+OF gpiolib, and the main visible risk is stale-data behavior because both read paths ignore errors from `pisosr_gpio_refresh()` and may return previously buffered bits after SPI failure.
