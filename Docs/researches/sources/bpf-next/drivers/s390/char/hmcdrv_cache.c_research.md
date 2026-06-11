# Research: sources/bpf-next/drivers/s390/char/hmcdrv_cache.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_cache.c`
- Purpose: optional read/cache layer for HMC drive FTP operations, mainly `DIR`, `NLIST`, and `GET`.
- Important symbols/config: singleton `hmcdrv_cache_file`; `hmcdrv_cache_get`, `hmcdrv_cache_do`, `hmcdrv_cache_cmd`; startup/shutdown allocate/free page-backed cache content.
- Dependencies/integration: wraps a lower-level transfer callback of type `hmcdrv_cache_ftpfunc`; keyed by FTP command, filename, offset, timeout, and cached file size.
- Risks/study notes: only one cached file/command exists at a time; cache is invalidated on writes or read errors; content caching only happens when the configured cache buffer is at least as large as the requested transfer.
