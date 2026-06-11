# Research: sources/bpf-next/fs/ocfs2/xattr.c

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/ocfs2/xattr.c`
- Purpose: OCFS2 extended-attribute implementation for lookup, list, set/remove, external value storage, indexed xattr trees, refcount/reflink handling, and security/trusted/user handler glue.
- Important symbols: `ocfs2_xattr_search` models a lookup across inode/block/bucket storage; `ocfs2_xa_loc` plus `ocfs2_xa_loc_operations` abstracts three storage backends; `ocfs2_xattr_set_ctxt` carries transaction/allocation/dealloc state; `def_xv` is the default external-value root.
- Storage model: xattrs can live inline in inode body, in a standalone `ocfs2_xattr_block`, or in bucket leaves of an indexed xattr tree. Small values are local; values larger than `OCFS2_XATTR_INLINE_SIZE` are stored in extent-backed external value trees.
- Core flows: `ocfs2_listxattr`, `ocfs2_xattr_get[_nolock]`, `ocfs2_xattr_set[_handle]`, `ocfs2_xattr_remove`, `ocfs2_xattr_attach_refcount_tree`, and `ocfs2_reflink_xattrs` are the main external entry points.
- Dependencies: heavily tied to OCFS2 journaling/allocation/refcount infrastructure (`journal.h`, `alloc.h`, `refcounttree.h`, `suballoc.h`, `uptodate.h`, `buffer_head_io.h`), Linux xattr/security APIs, and ECC validation/recompute for metadata blocks and buckets.
- Integration role: this is the bridge between VFS xattr handlers and OCFS2’s clustered on-disk layout, including space reservation, transaction credit estimation, CoW/refcount handling, and inode feature-bit updates.
- Risks: correctness depends on many restart/extend transaction paths; partial failures intentionally leak clusters rather than persist corrupt xattrs; bucket/index code relies on hash ordering and split/defrag invariants; many `BUG_ON` checks indicate strong assumptions around layout and value placement.
- Study notes: read in layers: inline/block paths first (`ocfs2_xattr_ibody_*`, `ocfs2_xattr_block_*`), then generic mutator logic (`ocfs2_xa_*`), then indexed bucket/tree growth/split helpers, then refcount/reflink code. The most reusable concept is the backend-neutral `ocfs2_xa_loc` abstraction.
