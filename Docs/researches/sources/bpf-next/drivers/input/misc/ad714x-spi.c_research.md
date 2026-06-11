# Research: sources/bpf-next/drivers/input/misc/ad714x-spi.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/ad714x-spi.c`
SPI bus wrapper for the same AD714x core. It constructs AD714x SPI command words (`AD714x_SPI_CMD_PREFIX`, optional read bit), performs two-transfer reads and paired-word writes, and hands control to `ad714x_probe()` with BUS_SPI. Integration is a plain SPI driver named `ad714x_captouch`; like the I2C wrapper, the visible code is about transport framing, not touch-processing policy.
