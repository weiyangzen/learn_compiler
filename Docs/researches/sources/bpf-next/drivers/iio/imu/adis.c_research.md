# Research: sources/bpf-next/drivers/iio/imu/adis.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/imu/adis.c`
Purpose: common ADIS SPI helper library for register access, bit updates, IRQ enable, status checking, reset/startup, and single conversions. Important symbols: `__adis_write_reg()`, `__adis_read_reg()`, `__adis_update_bits_base()`, `__adis_enable_irq()`, `__adis_check_status()`, `__adis_initial_startup()`, `adis_single_conversion()`, and `adis_init()`. Dependencies: SPI message construction with optional paged addressing, `struct adis_data` chip descriptors/timeouts, optional reset GPIO, and IIO device private data linkage. Integration role: hides ADIS protocol details so chip drivers mostly provide channel tables and chip-specific register metadata. Risks/study notes: read/write helpers only support 1/2/4-byte writes and 2/4-byte reads; startup behavior depends heavily on `adis_data` correctness; namespace export strings vary (`IIO_ADISLIB` vs one `IIO_ADIS_LIB` typo on `__adis_reset`).
