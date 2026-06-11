# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/qsfp.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/qsfp.c`
- Purpose: implements bit-banged I2C over chip CSRs, generic I2C/QSFP read-write helpers, QSFP cache refresh, cable-info access, module-presence detection, and a text dump of cached module data.
- Important symbols/config: `init_i2c_bus()` builds Linux `i2c-algo-bit` adapters backed by CSR GPIO-style operations; `i2c_read()`/`i2c_write()` are generic helpers requiring the chip resource lock; `qsfp_read()`/`qsfp_write()` manage SFF-8636 page selection and the 128-byte boundary rule; `refresh_qsfp_cache()` populates the driver’s flattened 128-byte-page cache; `get_cable_info()` serves cached data but live-refreshes the dynamic monitor range.
- Dependencies/integration: uses chip resource locking, `struct hfi1_i2c_bus`, Linux I2C core, QSFP layout macros from `qsfp.h`, and port state in `struct hfi1_pportdata`. `platform.c` consumes the cache and live accessors for media tuning.
- Risks: hardware timing is manual (`udelay`, `mdelay`), page selection is stateful, and cache validity is explicit. Error paths often zero-fill user-visible buffers rather than propagating partial data. `refresh_qsfp_cache()` only fetches optional upper pages when advertised present; absent or unreadable pages are silently zeroed.
- Study notes: there are two address models here: raw QSFP device addressing in 256-byte pages for `qsfp_read/write()`, and the driver’s flattened 128-byte “cable info” view used by `refresh_qsfp_cache()` and `get_cable_info()`.
