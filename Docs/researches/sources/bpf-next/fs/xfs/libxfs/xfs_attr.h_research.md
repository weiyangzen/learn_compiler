# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr.h

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr.h`
- Purpose: shared xattr interface and state definitions for libxfs. It defines list context, delayed-operation context, public prototypes, and the attr state machine contract.
- Important symbols/configuration:
  - `ATTR_MAX_VALUELEN`: 64KiB user/kernel limit for values and attr-list buffers.
  - `struct xfs_attr_list_context`: iteration/output state for listing xattrs.
  - `struct xfs_attr_intent`: deferred-op payload, including `xattri_da_state`, `xattri_da_args`, remote-allocation progress, and op flags.
  - `enum xfs_delattr_state`: all deferred set/remove/replace states.
  - `xfs_attr_is_shortform`, `xfs_attr_init_add_state`, `xfs_attr_init_remove_state`, `xfs_attr_init_replace_state`: inline state-selection helpers.
  - `xfs_attr_sethash`: canonical hash setup using namespace-aware hashing.
- Dependencies:
  - Depends on inode, transaction, da-args, bmap extent types, and namespace bits/macros defined elsewhere.
  - Hashing delegates to `xfs_attr_hashval` in `xfs_attr.c`.
- Integration role: establishes the ABI between top-level attr orchestration and lower-level leaf/remote routines. The inline state initializers encode assumptions used directly by `xfs_attr_set_iter`.
- Risks:
  - Enum sequencing is semantically significant; comments explicitly say add/remove states must stay adjacent for replace setup.
  - `xfs_attr_init_add_state` assumes null attr fork only occurs in pure-remove completion paths.
  - The long state-machine comments are documentation, not executable checks; drift between diagram and code would be hard to detect automatically from this file alone.
- Study notes:
  - The diagrams are useful for understanding why attr replace can start from remove or add depending on logging mode.
  - `xfs_attr_intent_op()` is the small but important decoder for attr intent type flags.
