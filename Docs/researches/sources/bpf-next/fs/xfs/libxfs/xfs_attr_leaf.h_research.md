# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.h

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.h`
- Purpose: header for leaf/shortform attr helpers and the in-core leaf-header representation.
- Important symbols:
  - `struct xfs_attr3_icleaf_hdr`: normalized leaf header with 32-bit `firstused`.
  - Public leaf APIs for conversion, lookup, add/remove, split/shrink, buffer reads, and header translation.
- Dependencies:
  - Exposes interfaces used by `xfs_attr.c`, da-btree code, remote-value code, and list code.
  - Depends on on-disk leaf structs/macros declared elsewhere.
- Integration role: formalizes the boundary between attr orchestration and leaf implementation. The 32-bit `firstused` comment explains a core invariant relied on by the `.c` file.
- Risks:
  - Callers must respect ownership/index invariants when using `xfs_attr3_leaf_clearflag` / `flipflags`.
  - API surface mixes shortform, leaf, and shrink/grow helpers; misuse could skip needed format checks.
- Study notes:
  - This header is a compact map of the main leaf behaviors; pair it with `xfs_attr_leaf.c` when tracing a set/remove flow.
