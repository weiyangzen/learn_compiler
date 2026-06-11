# Research: sources/bpf-next/include/linux/spi/spi_gpio.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/spi_gpio.h`
Platform-data header for the `spi_gpio` bitbanged host. It only defines `struct spi_gpio_platform_data { u16 num_chipselect; }` and documents the expected platform-device naming and ID convention. Integration role is board setup for a GPIO-backed SPI master. No runtime logic is present here.
