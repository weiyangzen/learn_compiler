# Research: sources/bpf-next/fs/jfs/jfs_extent.c

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_extent.c`
- Purpose: allocates and records regular file extents, including hint-based locality, not-recorded extent support, and fallback to smaller contiguous allocations.
- Important symbols: `extAlloc`, `extHint`, `extRecord`; internal helpers `extBalloc` and `extRoundDown`.
- Configuration/behavior: `extAlloc()` caps requests at `MAXXLEN`, derives file offset in filesystem blocks, tries to extend a previous extent when the hint is adjacent and `XAD_NOTRECORDED` state matches, and otherwise inserts a new xad.
- Dependencies: xtree operations (`xtLookup`, `xtInsert`, `xtExtend`, `xtUpdate`), block allocator (`dbAlloc`, `dbFree`), quota accounting, `txBeginAnon`, and `JFS_IP(ip)->commit_mutex` for commit serialization.
- Integration role: this is the file-data allocation layer between higher-level write/truncate paths and the xtree/block allocator.
- Risks: allocation success is decoupled from xtree insertion success, so cleanup paths matter; `extBalloc()` deliberately shrinks requests by powers of two down to a page-sized minimum, which affects fragmentation and writeback behavior; read-only detection uses `isReadOnly(ip)`, which here means “no log attached”.
- Study notes: `extHint()` and the “extend previous extent” branch in `extAlloc()` explain JFS’s locality strategy better than the allocator itself.
