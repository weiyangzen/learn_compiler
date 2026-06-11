# Research: sources/bpf-next/fs/jfs/jfs_xtree.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/jfs_xtree.c`
Purpose: core JFS extent B+-tree manager for file block mapping, growth, split/merge, and truncation. It owns lookup and mutation of `xad_t` extents stored either inline in the inode root or in xtree pages.

Important symbols/configuration: `XT_CMP`, `XT_PUTENTRY`, `xt_getpage()` page sanity check, `xtSearch()` with `BT_SEQUENTIAL` fast-path heuristics, `xtInsert()/xtAppend()/xtExtend()/xtUpdate()` for extent mutation, `xtSplitUp()/xtSplitPage()/xtSplitRoot()` for structural splits, `xtInitRoot()` for inline root setup, `xtTruncate()/xtTruncate_pmap()` for multi-mode truncation (`COMMIT_PWMAP`, `COMMIT_WMAP`, `COMMIT_PMAP`). `MAX_TRUNCATE_LEAVES` intentionally limits one truncate transaction.

Dependencies/integration: tightly coupled to JFS metapages, transaction/log locking (`txLock`, `tlckXTREE`, `xtlock`), block allocators (`dbAlloc`, `dbAllocBottomUp`, `dbFree`), quota (`dquot_alloc_block/free_block`), inode-private xtree state (`JFS_IP(ip)->btorder/btindex`), and generic B-tree helpers/macros from `jfs_btree.h`.

Risks: this is pin/unpin-heavy and branchy; correctness depends on exact page lifecycle and lock/log bookkeeping. Split code has fragile recovery paths. `xtTruncate()` is deliberately partial and requires callers to loop/commit again. Visible subtlety: `xtSplitUp()` preallocates multiple split pages via `pxdlist`; rollback is not obvious in the allocation loop itself, so recovery semantics depend on higher-level transaction cleanup.

Study notes: track the common path `xtSearch() -> XT_GETSEARCH -> leaf edit/split`. For truncation, follow the backward walk and distinguish “free from persistent map later” vs “free from working map now”.
