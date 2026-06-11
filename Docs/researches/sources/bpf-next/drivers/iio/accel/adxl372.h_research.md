# Research: sources/bpf-next/drivers/iio/accel/adxl372.h

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl372.h`
- Shared header for the ADXL371/372 core and bus drivers.
- Important symbols: `ADXL372_REVID`, `struct adxl372_chip_info`, exported chip descriptors `adxl371_chip_info` / `adxl372_chip_info`, `adxl372_probe()`, and `adxl372_readable_noinc_reg()`.
- Integration role: transports pass a variant-specific `chip_info` into the common probe, letting one core support multiple part behaviors.
- Study note: `chip_info` is the main compatibility surface here; differences in ODR tables, timer scaling, max ODR, and FIFO capability all flow from it.
