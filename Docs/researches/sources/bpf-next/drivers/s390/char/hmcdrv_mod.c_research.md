# Research: sources/bpf-next/drivers/s390/char/hmcdrv_mod.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_mod.c`
- Purpose: module init/exit wrapper for HMC drive DVD access.
- Important symbols/config: module param `cachesize` defaulting to `HMCDRV_CACHE_SIZE_DFLT`; `hmcdrv_mod_init()` probes FTP service, starts cache, then initializes device node; `hmcdrv_mod_exit()` tears down device then cache.
- Dependencies/integration: ties together `hmcdrv_ftp_probe()`, `hmcdrv_cache_startup()/shutdown()`, and `hmcdrv_dev_init()/exit()`.
- Risks/study notes: init error handling is linear and only unwinds cache after device-init failure; probe is intentionally run before cache startup.
