# Research: sources/bpf-next/drivers/iio/dac/ad5592r-base.h

Source group: `group-001942-d9fe0c25dde2`
Grouped report: `Docs/researches/groups/group-001942-d9fe0c25dde2_research.md`

## `sources/bpf-next/drivers/iio/dac/ad5592r-base.h`
- Shared protocol/state header for the AD5592R/AD5593R family; defines register numbers, control bits, transport callback ABI, and the cached per-device state consumed by both SPI and I2C front-ends.
- Core definitions are `enum ad5592r_registers`, `struct ad5592r_rw_ops`, and `struct ad5592r_state` with cached DAC values, GPIO mode/value bitmaps, scale cache, and DMA-aligned SPI scratch fields.
- Integration role is to stabilize the cross-file contract between `ad5592r-base.c` and the bus-specific drivers; study note: arrays and caches are fixed at 8 channels, so any family extension or transport change must preserve that assumption.
