# Research: sources/bpf-next/drivers/iio/common/ssp_sensors/ssp_iio.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/ssp_sensors/ssp_iio.c`
Purpose: common IIO buffer helpers for SSP sensor clients. Important symbols: `ssp_common_buffer_postenable()` allocates a DMA-capable scan buffer and enables the underlying SSP sensor; `ssp_common_buffer_postdisable()` disables the sensor and frees the buffer; `ssp_common_process_data()` copies the payload and appends a timestamp derived from trailing little-endian time delta data. Dependencies: exported SSP control APIs from the core driver, IIO buffer helpers, `get_unaligned_le32()`, and the per-device `struct ssp_sensor_data` private state from `ssp_iio_sensor.h`. Integration role: shared glue used by concrete SSP sensor drivers so they do not need to reimplement buffer enable/disable or timestamp handling. Risks: `ssp_common_process_data()` assumes the frame always carries `len` bytes plus a trailing 32-bit delta; if firmware framing changes, timestamps or copies will be wrong. Study notes: scan buffer allocation is deferred until postenable because `scan_bytes` is not final earlier in IIO setup.
