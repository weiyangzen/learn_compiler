# Research: sources/bpf-next/fs/smb/client/cifsfs.h

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsfs.h`
- Purpose: public local header for CIFS VFS-facing declarations, inode/file op exports, and small utility helpers.
- Important symbols: `cifs_uniqueid_to_ino_t()`, `cifs_set_time()/cifs_get_time()`, declarations for inode ops, file ops, mount entrypoint `cifs_smb3_do_mount()`, temp/silly rename prefixes, and version constants `SMB3_PRODUCT_BUILD` / `CIFS_VERSION`.
- Dependencies/config: depends on VFS types plus symbols defined across the client subtree; `CONFIG_CIFS_XATTR` and `CONFIG_CIFS_NFSD_EXPORT` gate some declarations/macros.
- Integration role: thin API surface between `cifsfs.c` and the rest of the client implementation, especially for VFS registration and cross-file symbol sharing.
- Risks/study notes: mostly declarative; the only real logic is inode-number squashing on 32-bit via `hash_64()`, which means inode identity is lossy on narrow `ino_t`.
