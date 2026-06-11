# Research: sources/bpf-next/fs/jfs/jfs_dtree.c

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_dtree.c`
- Purpose: implements JFS directory storage as a slot-based B+-tree with inline-root startup, page extension/splitting, case-insensitive search support for `JFS_OS2`, and optional persistent readdir indexing via `JFS_DIR_INDEX`.
- Important symbols: `dtSearch`, `dtInsert`, `dtDelete`, `dtModify`, `jfs_readdir`; split/merge helpers `dtSplitUp`, `dtSplitPage`, `dtExtendPage`, `dtSplitRoot`, `dtDeleteUp`, `dtRelink`; entry helpers `dtInsertEntry`, `dtMoveEntry`, `dtDeleteEntry`, `dtTruncateEntry`; validators `check_dtroot`, `check_dtpage`.
- Configuration/behavior pivots: `DO_INDEX(ip)` enables the directory table and persistent cookies; `JFS_OS2` uppercases search/router keys for case-insensitive ordering; root starts inline (`psize = 288`) and transitions to external pages as it grows.
- Dependencies: heavily coupled to metapage I/O (`read_metapage`, `get_metapage`), xtree block mapping (`xtLookup`, `xtInsert`, `xtTruncate`), block allocator (`dbAlloc`, `dbReAlloc`, `dbFree`), quota ops, Unicode helpers, and transaction/logging primitives (`txLock`, `txMaplock`, `txLinelock`, `BT_*` macros).
- Integration role: this is the core directory mutation/traversal engine used by lookup/create/remove/rename/readdir, and it also maintains the persistent directory index table that `jfs_readdir()` uses for stable resume positions.
- Risks: correctness depends on keeping three structures in sync at once: slot freelists, sorted index table (`stbl`), and persistent dir table; split/extend paths have many rollback branches and quota/block allocation interactions; case-insensitive duplicate handling is subtle; `jfs_readdir()` includes runtime repair (`add_missing_indices`) because on-disk state can be partially inconsistent.
- Study notes: trace one path end-to-end through `dtSearch` -> `dtInsert`/`dtDelete`; then study how `modify_index()` is called whenever `stbl` positions change, because that is the key link between tree mutation and readdir cookie stability.
