# Research: sources/bpf-next/drivers/iio/magnetometer/st_magn.h

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/st_magn.h`
- Purpose/integration: shared header for ST magnetometer transport/core files, mainly defining supported device-name strings and the buffer/trigger interface used by the common core.
- Key symbols/config: device-name macros (`LIS3MDL_MAGN_DEV_NAME`, `IIS2MDC_MAGN_DEV_NAME`, etc.); conditional `CONFIG_IIO_BUFFER` API exposing `st_magn_allocate_ring()` and `st_magn_trig_set_state()`, with `ST_MAGN_TRIGGER_SET_STATE` collapsing to `NULL` when buffering is disabled.
- Risks/study notes: small but important ABI glue layer; if adding a new ST magnetometer variant, this header is where the canonical name used across OF/I2C/SPI/core must stay aligned.
