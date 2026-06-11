# Research: sources/bpf-next/drivers/s390/char/sclp_cpi_sys.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_cpi_sys.c`
- Purpose: sysfs and exported helper for SCLP control-program identification (CPI) data submission.
- Important symbols: fixed-width CPI fields (`system_name`, `sysplex_name`, `system_type`, `system_level`), `cpi_prepare_req()`, `cpi_req()`, input validators `check_string()` / `set_string()`, and exported `sclp_cpi_set_data()`.
- Dependencies/integration: transiently registers `sclp_cpi_event` for `EVTYP_CTLPROGIDENT_MASK`, builds an SCCB on a DMA page, and sends via `sclp_add_request()`.
- Risks: every `set` operation registers/unregisters the listener around a single request; string validation only permits alnum plus `$@# ` and max 8 chars; request completion success still requires response code `0x0020`.
- Study notes: sysfs writes update cached fields first, then `set` triggers transmission; the exported helper combines validation, state update, and send under one mutex.
