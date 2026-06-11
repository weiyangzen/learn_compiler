# Research: sources/bpf-next/fs/btrfs/ref-verify.c

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/ref-verify.c`
- Purpose: debug-only in-memory verifier for extent/backref accounting. It builds and maintains an expected reference model and checks delayed-ref updates against it.
- Important symbols/configuration: `block_entry` is keyed by extent `bytenr`; each block tracks total refs, per-root refs (`root_entry`), detailed refs (`ref_entry`), and a history log (`ref_action`) with optional stack traces (`CONFIG_STACKTRACE`).
- Main logic: `btrfs_build_ref_tree()` walks the extent tree at mount time, parsing extent items and inline/shared refs via `process_extent_item()`/`process_leaf()` and populating rbtrees. `btrfs_ref_tree_mod()` then updates this model for delayed-ref actions (`BTRFS_ADD_DELAYED_EXTENT`, `BTRFS_ADD_DELAYED_REF`, `BTRFS_DROP_DELAYED_REF`) and sanity-checks reuse/drop cases.
- Dependencies: Btrfs extent-tree accessors, path walking, delayed-ref structures, tree locking helpers, mount options (`REF_VERIFY`), and Linux rbtree/list/spinlock/stacktrace APIs.
- Integration role: diagnostic guardrail for Btrfs debug builds. It is not part of normal runtime semantics; it helps catch mismatched ref updates, stale reallocation, missing roots, and impossible drop/add sequences.
- Risks: the model intentionally persists block history until unmount, so memory use can grow with filesystem activity. On any verification failure it clears the ref cache and disables `REF_VERIFY`, which avoids cascading noise but also stops further checking after the first detected inconsistency.
- Study notes: pay attention to the distinction between `generic_ref->ref_root` and `generic_ref->real_root`, because the verifier stores both the on-disk ref identity and the modifying root for diagnostics. Metadata and data refs are normalized differently depending on `parent`.
