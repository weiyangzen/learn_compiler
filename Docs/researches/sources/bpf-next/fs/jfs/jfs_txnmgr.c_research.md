# Research: sources/bpf-next/fs/jfs/jfs_txnmgr.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_txnmgr.c`
- Purpose: JFS transaction manager: allocates transaction blocks/locks, coordinates transaction begin/commit/abort, formats log records through type-specific helpers, updates allocation maps, and runs background lazy-commit/sync workers.
- Important symbols/configuration: global `TxAnchor` tracks free tids/tlocks, wait queues, anonymous transactions, and lazy unlock queue; tunables `nTxBlock` and `nTxLock`; watermarks `TxLockLWM/HWM/VHWM`; major flows are `txBegin`, `txLock`, `txCommit`, `txRelease`, `txUnlock`, `txUpdateMap`, `jfs_lazycommit`, `jfs_sync`.
- Dependencies/integration: tightly coupled to log manager (`lmLog`, `lmGroupCommit`, `jfs_flush_journal`, `jfs_syncpt`) and metapages (`metapage_nohomeok`, `force_metapage`, `discard_metapage`); record builders `diLog/dtLog/xtLog/mapLog/dataLog` encode `struct lrd` variants defined in `jfs_logmgr.h`; allocation map updates call `dbUpdatePMap`, `dbFree`, `diUpdatePMap`.
- Risks/study notes: lock ordering is subtle because code mixes `TXN_LOCK`, per-inode commit mutexes, metapage locks, and log locks; lazy commit changes object lifetime rules (`tblkGC_LAZY`, extra inode ref for deletes); study the distinction between anonymous tlocks and regular tids, because `txLock()` can transfer ownership from tid 0 into a real transaction.
