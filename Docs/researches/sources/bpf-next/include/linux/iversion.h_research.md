# Research: sources/bpf-next/include/linux/iversion.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/iversion.h`
- Purpose: defines the VFS inode change-attribute (`i_version`) interface, including semantics for kernel-managed vs self-managed filesystems and how observers should compare/query it.
- Important symbols: `I_VERSION_QUERIED`, `I_VERSION_INCREMENT`, `inode_set_iversion*()`, `inode_peek_iversion*()`, `inode_inc_iversion*()`, `inode_query_iversion()`, `inode_maybe_inc_iversion()`, `inode_eq_iversion*()`, `time_to_chattr()`.
- Dependencies: `struct inode` and `atomic64_*` via `<linux/fs.h>`; external implementations of `inode_maybe_inc_iversion()` and `inode_query_iversion()`.
- Integration role: shared contract between VFS, local filesystems, and network filesystems. The low bit of `inode->i_version` is overloaded as an internal “queried” flag, so raw and cooked helpers must not be mixed casually.
- Risks: callers that persist or compare the raw value can mis-handle the embedded flag; filesystems that set `SB_I_VERSION` but fail to update directory namespace changes violate the documented coherency model.
- Study notes: kernel-managed paths shift observable values left by `I_VERSION_QUERIED_SHIFT`; self-managed users like NFS/AFS are expected to use the raw helpers.
