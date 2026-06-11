# Research: sources/bpf-next/fs/smb/client/cifsfs.c

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsfs.c`
- Purpose: main CIFS/SMB3 VFS module implementation for superblock setup, mount/unmount, inode/file op tables, module parameters, caches, workqueues, and module init/exit.
- Important symbols: globals like `enable_oplocks`, `global_secflags`, `CIFSMaxBufSize`; lifecycle functions `cifs_read_super()`, `cifs_kill_sb()`, `cifs_smb3_do_mount()`, `init_cifs()`, `exit_cifs()`; operation tables `cifs_super_ops`, `cifs_*_inode_ops`, `cifs_*_file_ops`.
- Dependencies/config: ties together VFS, netfs, fscache, DFS/SWN upcalls, SPNEGO, idmap, workqueues, and per-dialect `server->ops`; many paths are feature-gated with `CONFIG_CIFS_*`.
- Integration role: this is the subsystem entry point that registers `cifs` and `smb3` filesystems, creates slabs/mempools/workqueues, selects mount behavior, and wires VFS operations to lower CIFS protocol code.
- Risks/study notes: mount reuse and teardown are stateful and cross-linked through `cifs_sb`, `tcon_link`, and cached directory/file state, so ordering matters. The copy/remap helpers also enforce cache invalidation and remote EOF updates; those are worth studying for coherency guarantees and failure recovery.
