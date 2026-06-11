# Research: sources/bpf-next/drivers/iio/chemical/ags02ma.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/ags02ma.c`
Minimal I2C driver for the Aosong AGS02MA TVOC sensor. Core pieces are CRC-checked register reads via `ags02ma_register_read()`, fixed processing delays per command, one `IIO_CONCENTRATION` VOC channel, and scale reported as ppb. Integration role is direct-mode measurement only; risk is strong dependence on synchronous sleeps and fixed timing, with no caching or buffering.
