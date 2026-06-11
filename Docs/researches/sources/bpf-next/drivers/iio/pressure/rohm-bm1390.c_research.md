# Research: sources/bpf-next/drivers/iio/pressure/rohm-bm1390.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/rohm-bm1390.c`
- Purpose: Full regmap-based I2C driver for ROHM BM1390 with direct reads, FIFO-backed hardware buffering, optional DRDY trigger, and software-managed timestamps.
- Key symbols: regmap access tables, `bm1390_pressure_read()`, `bm1390_meas_set()`, FIFO machinery `__bm1390_fifo_flush()/bm1390_fifo_flush()`, trigger handlers, watermark handling, and `bm1390_chip_init()`.
- Dependencies/integration: uses regulator `"vdd"`, regmap, IIO triggered buffers, optional IRQ-backed trigger/FIFO mode, and OF compatible `"rohm,bm1390glv-z"`.
- Risks/study notes: `bm1390_read_data()` always returns `0` after attempting a read, even if the read failed, which can suppress direct-read errors. FIFO timestamp interpolation is a core behavior to study if buffered accuracy matters.
