# Research: sources/bpf-next/drivers/s390/char/sclp_sd.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_sd.c`
- Purpose: Store Data support with asynchronous event matching and sysfs exposure of retrievable data entities.
- Important symbols: `struct sclp_sd_evbuf`, `struct sclp_sd_listener`, `struct sclp_sd_file`, event listener queue, `sclp_sd_sync()`, `sclp_sd_store_data()`, and sysfs object creation under `/sys/firmware/sclp_sd/`.
- Dependencies/integration: registers for `EVTYP_STORE_DATA_MASK`, uses `sclp_sync_request()`, `base_asce_alloc()/free()` for translation tables, async work for background reloads, and vmalloc/vfree for potentially multi-page results.
- Risks: store-data flow is two-stage (size query then data retrieval) and may need explicit HALT on interruption/timeout to avoid leaking active firmware-side transfers; listener matching uses SCCB physical address as event id.
- Study notes: current init path creates only the `config` entity (`SD_DI_CONFIG`); binary `data` reads are snapshot reads protected by a mutex, and `reload` triggers a fresh fetch plus `KOBJ_CHANGE`.
