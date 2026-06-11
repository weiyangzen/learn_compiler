# Research: sources/bpf-next/fs/jfs/Makefile

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/Makefile`
- Purpose: build manifest for the JFS module. `jfs.o` is assembled from the listed core translation units, with `acl.o` added only under `CONFIG_JFS_POSIX_ACL`.
- Dependencies/integration/risk: this file shows the subsystem decomposition; notably `xattr.o` is always part of `jfs-y`, while ACL support is optional. Useful study note for link-time ownership: file/inode/ioctl/resize/xattr are all peers in the main module, not separate submodules.
