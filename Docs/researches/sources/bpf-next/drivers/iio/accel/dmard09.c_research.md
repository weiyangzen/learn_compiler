# Research: sources/bpf-next/drivers/iio/accel/dmard09.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/dmard09.c`
Very small I2C driver for the Domintech DMARD09. It validates a single chip ID, bulk-reads an 8-byte status/data window starting from `DMARD09_REG_STAT`, then extracts one axis from cached block data because individual X/Y/Z register reads are unreliable. Dependencies are SMBus block reads, unaligned helpers, and IIO direct mode only. Integration role: intentionally works around chip register-caching behavior by always reading the status block first. Risks/study notes: channels advertise `IIO_CHAN_INFO_SCALE` but the visible `read_raw` implementation never handles scale, so user-visible capability may be incomplete/inconsistent.
