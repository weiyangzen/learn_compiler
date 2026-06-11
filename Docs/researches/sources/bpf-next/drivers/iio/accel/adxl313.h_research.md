# Research: sources/bpf-next/drivers/iio/accel/adxl313.h

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl313.h`
- Purpose: shared register/structure header for ADXL312/313/314 support.
- Important symbols/configuration: register addresses, FIFO/interrupt bitfields, device IDs, range/rate masks, `enum adxl313_device_type`, `struct adxl313_data`, `struct adxl313_chip_info`, exported regmap access tables, `adxl313_is_volatile_reg()`, and `adxl313_core_probe()`.
- Dependencies/integration: shared by the core and bus wrappers; the exported symbols are the ABI between `adxl313_core.c` and `adxl313_i2c.c`/`adxl313_spi.c`.
- Risks/study notes: `struct adxl313_data` embeds transfer and FIFO buffers sized for buffered reads, so scan layout/endian assumptions in the core directly depend on this header.
