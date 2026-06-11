# Research: sources/bpf-next/fs/ocfs2/refcounttree.h

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/refcounttree.h`
- Purpose: Declares the refcount tree object and exports the public APIs for refcount mutation, CoW, reflink, and related helpers.
- Important symbols: `struct ocfs2_refcount_tree` combines rb-tree membership, generation tracking, kref lifetime, rwsem/DLM lock state, and metadata-cache hooks; `struct ocfs2_post_refcount` is an extension point for extra work that must run in the same transaction as refcount updates.
- Dependencies/configuration: Pulls together inode, buffer-head, allocation-context, dealloc-context, xattr, and journaling-facing interfaces without defining their internals here.
- Integration role: Header contract between refcount/reflink code and the rest of OCFS2, especially xattr code, extent modification paths, and ioctl/remap call sites.
- Risks: API callers must satisfy lock/transaction preconditions documented only in code comments or implementation; `ocfs2_post_refcount` makes credit accounting the caller’s responsibility.
- Study notes: Use this as the map of externally consumable entrypoints; it is most useful after understanding the implementation’s lock and transaction model.
