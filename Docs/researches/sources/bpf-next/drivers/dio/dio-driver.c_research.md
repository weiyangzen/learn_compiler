# Research: sources/bpf-next/drivers/dio/dio-driver.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dio/dio-driver.c`
- Purpose: provides DIO bus/driver-model glue: match, probe, register, unregister, and bus registration.
- Key symbols/config: `dio_match_device()`, `dio_device_probe()`, `dio_bus_match()`, `dio_register_driver()`, `dio_unregister_driver()`, `dio_bus_type`.
- Dependencies/integration: depends on `struct dio_dev`, `struct dio_driver`, `dio_bus_type`, and ID helpers like `DIO_WILDCARD` and `DIO_NEEDSSECID`. Uses generic driver core `driver_register()`/`driver_unregister()`.
- Risks/study notes: matching is asymmetric for IDs needing secondary IDs versus low-byte-only IDs. Probe binds only if `d->driver` is still unset and normalizes nonnegative driver `probe()` returns to success.
