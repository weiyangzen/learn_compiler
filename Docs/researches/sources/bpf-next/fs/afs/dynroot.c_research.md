# Research: sources/bpf-next/fs/afs/dynroot.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/dynroot.c`
- **Purpose:** Implements the synthetic “dynamic root” namespace that exposes cells as automountable pseudo-directories plus `@cell` / `.@cell` symlinks.
- **Key symbols:** `afs_dynroot_lookup()`, `afs_dynroot_readdir()`, `afs_iget_pseudo_dir()`, `afs_lookup_atcell()`, `afs_dynroot_iget_root()`, and `afs_dynroot_dentry_operations`.
- **Dependencies/integration:** Builds pseudo inodes on top of the ordinary AFS vnode wrapper, uses cell discovery/reference APIs (`afs_lookup_cell()`, `afs_get_cell()` / `afs_unuse_cell()`), and reuses `afs_d_automount` for mount transitions.
- **Risks/study notes:** `dentry->d_fsdata` stores a cell reference for pseudo mountpoints, so release semantics matter. `@cell` link reads have distinct RCU and locked paths over `net->ws_cell`. This code is synthetic and bypasses normal directory blob machinery entirely.
