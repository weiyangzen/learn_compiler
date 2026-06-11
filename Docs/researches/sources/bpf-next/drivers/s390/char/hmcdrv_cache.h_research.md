# Research: sources/bpf-next/drivers/s390/char/hmcdrv_cache.h

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/hmcdrv_cache.h`
- Purpose: header for the HMC drive cache wrapper.
- Important symbols/config: default size `HMCDRV_CACHE_SIZE_DFLT`; callback typedef `hmcdrv_cache_ftpfunc`; cache API prototypes.
- Dependencies/integration: shared by HMC drive transport code and cache-aware frontend code.
- Risks/study notes: API shape reinforces the single-wrapper design rather than a generic cache subsystem.
