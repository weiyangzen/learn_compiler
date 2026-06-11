# Research: sources/bpf-next/drivers/iio/dac/ad5446-spi.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/dac/ad5446-spi.c`
Purpose: SPI front-end for the AD5446 core, covering many single-channel ADI and TI-compatible DACs. Important symbols: `ad5446_write()` sends BE16 frames, `ad5660_write()` handles 24-bit transfers, and per-chip `ad5446_chip_info` entries select resolution, shift, internal reference, powerdown support, and write function. Dependencies: shared core via `ad5446_probe()`, SPI/OF match data, and unaligned helpers for 24-bit writes. Integration role: transport/variant selection layer for the reusable AD5446 IIO core. Risks: compatibility aliases intentionally map some part numbers to “similar enough” chip infos, so behavior depends on those equivalence assumptions. Study notes: compare chip-info entries to see which devices support powerdown sysfs and which rely on fixed internal references.
