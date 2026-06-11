# Research: sources/bpf-next/kernel/bpf/bpf_inode_storage.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/bpf_inode_storage.c`
- Purpose: inode-backed local storage map implementation, mainly for BPF LSM / inode contexts.
- Important symbols: `DEFINE_BPF_STORAGE_CACHE(inode_cache)`, `inode_storage_ptr()`, fd-based syscall ops, helpers `bpf_inode_storage_get` and `bpf_inode_storage_delete`.
- Dependencies: generic local-storage core, inode storage blob lookup via `bpf_inode(inode)`, fd wrappers, RCU tracing locks, BTF ID for `struct inode`.
- Integration role: connects BPF local storage to inode owners, exposing both syscall CRUD via file descriptors and in-kernel helper access for typed inode pointers.
- Risks: storage only exists when `bpf_inode(inode)` returns a blob; helper comments assume callers hold a stable inode refcount; fd-based update/delete reject inodes without storage backing.
- Study notes: almost identical architecture to cgroup storage, but owner availability is conditional on inode blob support.
