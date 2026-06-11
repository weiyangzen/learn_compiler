# Research: sources/bpf-next/fs/jfs/jfs_metapage.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_metapage.h`
- Purpose: declares `struct metapage`, its flags, convenience helpers, and external APIs for acquiring/releasing metadata pages.
- Important symbols/configuration: common-prefix fields mirror `struct logsyncblk`; flags `META_locked`, `META_dirty`, `META_sync`, `META_discard`, `META_forcewrite`, `META_io`; access macros `read_metapage()` and `get_metapage()` route to `__get_metapage()`.
- Dependencies/integration: ties metapages directly into log-sync machinery via `lsn`, `clsn`, `log`, `synclist`; helpers like `metapage_nohomeok()`/`metapage_homeok()` are transaction-facing and used by `txLock`/`txUnlock`.
- Risks/study notes: `hold_metapage()`/`put_metapage()` intentionally preserve the folio lock across the pair, so misuse can deadlock; `nohomeok` is both a persistence gate and an extra folio refcount contract; study these helpers before reading transaction code.
