# Research: sources/bpf-next/drivers/iio/accel/adxl367.h

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl367.h`
- Small transport/core contract header for the ADXL367 stack.
- Important symbols: `struct adxl367_ops` currently exposes only `read_fifo()`, and `adxl367_probe()` takes `device`, `ops`, transport-private `context`, `regmap`, and IRQ.
- Integration role: lets I2C/SPI frontends share one core without duplicating IIO logic; binary interface is narrow and FIFO-centric.
- Study note: any new bus backend must satisfy FIFO semantics exactly as the core expects, including big-endian `__be16` sample layout.
