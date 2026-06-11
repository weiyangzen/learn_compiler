# Research: sources/bpf-next/fs/vboxsf/utils.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/utils.c`
Purpose: utility/conversion layer for `vboxsf`: inode allocation and initialization, path conversion, stat/revalidation, setattr/getattr, NLS translation, and directory buffer management.

- Important symbols: `vboxsf_new_inode()` allocates synthetic inode numbers from an IDR and bumps generations on wrap; `vboxsf_init_inode()` translates host attributes into Linux inode state; `vboxsf_inode_revalidate()` refreshes metadata and invalidates pagecache on mtime increase; `vboxsf_setattr()` translates Linux setattr requests into host `SHFL_INFO_*` operations; `vboxsf_path_from_dentry()` converts Linux paths to protocol `shfl_string`.
- Dependencies: NLS conversion helpers, VFS inode/time helpers, host RPC wrappers like `vboxsf_create`, `vboxsf_fsinfo`, and `vboxsf_dirinfo`.
- Integration role: central normalization layer used by `dir.c`, `file.c`, and `super.c`. Almost every host/VFS impedance mismatch is resolved here.
- Risks: inode numbers are synthetic and not stable across remount; revalidation treats any increased mtime as cache-invalidating, including self-writes. Path conversion uses `__getname()` buffers and must preserve alignment/limits. `vboxsf_dir_read_all()` treats positive return or `-EILSEQ` as end-of-dir/nonfatal, which is protocol-specific.
- Study notes: `force_restat` plus `ttl` is the main metadata coherency model. Reinit mode checks in `vboxsf_init_inode()` return `-ESTALE` if file type changed underneath the guest.
