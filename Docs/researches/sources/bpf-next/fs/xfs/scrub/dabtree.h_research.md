# Research: sources/bpf-next/fs/xfs/scrub/dabtree.h

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dabtree.h`
- Purpose: public interface and context definition for DA btree scrubbing.
- Core type: `struct xchk_da_btree` packages DA args, per-level hash and record-count tracking, traversal state, fork/block bounds, current tree level, scrub context, and opaque caller data.
- Callback model: `xchk_da_btree_rec_fn` lets higher-level scrubbers inspect leaf records while reusing the generic traversal in `dabtree.c`.
- Important APIs: `xchk_da_process_error`, `xchk_da_set_corrupt`, `xchk_da_set_preen`, `xchk_da_btree_hash`, and `xchk_da_btree`.
- Dependencies: tied to `xfs_da_args`, `xfs_da_state`, `XFS_DA_NODE_MAXDEPTH`, and scrub context types.
- Integration role: this is the shared contract for directory and attribute scrub code that wants DA topology checks.
- Risks/study notes: the header contains a duplicate declaration of `xchk_da_set_preen`; harmless to C compilation, but it is a small hygiene issue worth noting during code study.
