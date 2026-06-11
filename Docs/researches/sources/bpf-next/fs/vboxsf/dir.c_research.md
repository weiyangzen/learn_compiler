# Research: sources/bpf-next/fs/vboxsf/dir.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/dir.c`
Purpose: directory-side VFS operations for VirtualBox shared folders: open/read directory contents, lookup, create/remove/rename/symlink, and dentry revalidation.

- Important symbols: `vboxsf_dir_open()` opens a host directory and snapshots all entries via `vboxsf_dir_read_all()`; `vboxsf_dir_emit()` decodes packed `shfl_dirinfo` records into `dir_emit()` calls; `vboxsf_dir_lookup()` and `vboxsf_dentry_revalidate()` handle pathname resolution; `vboxsf_dir_create()` backs file/dir creation; `vboxsf_dir_atomic_open()` fuses create+open.
- Dependencies: uses `vboxsf_create_at_dentry()`, `vboxsf_close()`, `vboxsf_stat_dentry()`, `vboxsf_new_inode()`, `vboxsf_init_inode()`, `vboxsf_remove()`, `vboxsf_rename()`, `vboxsf_symlink()`, and NLS conversion via `vboxsf_nlscpy()`. It depends on the host protocol’s `shfl_createparms` and `shfl_dirinfo` layouts.
- Integration role: converts host directory semantics into Linux `file_operations`, `inode_operations`, and `dentry_operations`. It also manages cache coherency through `d_time` and `force_restat`.
- Risks: directory listing walks variable-sized host-provided records and relies on explicit bounds checks; comments note intentional unaligned accesses because the wire format is host-packed. `fake_ino` is synthetic and can truncate iteration on 32-bit overflow. Atomic-open paths must carefully transfer ownership of host handles.
- Study notes: the snapshot-style `readdir` design is notable: it reads the entire directory into linked buffers on open, then iterates memory only. Revalidation is separate and path-based, not handle-based.
