# Research: sources/bpf-next/fs/ocfs2/dcache.c

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dcache.c`
Handles OCFS2 dentry validation and per-dentry cluster lock attachment. Main logic is in `ocfs2_dentry_revalidate()`, alias matching (`ocfs2_find_local_alias()`), lock attachment/reuse (`ocfs2_dentry_attach_lock()`), release (`ocfs2_dentry_lock_put()`, `ocfs2_dentry_iput()`), and rename-aware movement (`ocfs2_dentry_move()`). It depends on OCFS2 inode/lock structures and uses `d_fsdata` both for negative-dentry generation tracking and positive-dentry `ocfs2_dentry_lock *`, so type/phase discipline matters. Risks are subtle races with pruning/final `dput()`, alias reuse across parents, and error cleanup when lock attachment fails before `d_instantiate()`; study the `dentry_attach_lock` global spinlock and the negative-to-positive dentry transition path.
