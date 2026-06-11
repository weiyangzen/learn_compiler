# Research: sources/bpf-next/drivers/iio/gyro/adxrs290.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/adxrs290.c`
Purpose: SPI driver for the dual-axis ADXRS290 gyro with optional hardware data-ready trigger and buffered capture.
Important symbols: identity checks on ADI/MEMS/DEV IDs; cached LPF/HPF indices drive `read_raw`, `write_raw`, and `read_avail`; `adxrs290_trigger_handler()` bulk-reads X/Y/temp into a timestamp-aligned buffer; custom trigger ops manage data-ready output/reset.
Dependencies/integration: SPI, IIO triggered buffer, optional IRQ-backed trigger, OF compatible `adi,adxrs290`; exposes debugfs register access.
Risks/study notes: filter state is cached after probe and on writes rather than re-read every access; raw path uses `iio_device_claim_direct()` to exclude buffer mode; no explicit range validation beyond table lookup.
