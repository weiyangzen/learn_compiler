# Research: sources/bpf-next/fs/smb/client/cifsglob.h

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsglob.h`
- Purpose: central internal data-model header for the CIFS client, defining global constants, state enums, per-server/session/tree/file/inode structs, operation vectors, flags, and helper inlines.
- Important symbols: `struct smb_version_operations`, `struct TCP_Server_Info`, `struct cifs_ses`, `struct cifs_tcon`, `struct cifsFileInfo`, `struct cifsInodeInfo`, `struct cifs_fattr`, request/mid structs, mount/security/cache flag macros, and lock-order documentation.
- Dependencies/config: aggregates common SMB headers, mount UAPI, ACL definitions, netfs/fscache types, dialect-specific protocol headers, and many `CONFIG_CIFS_*` conditionals.
- Integration role: this is the core ABI inside the client subtree; virtually every `.c` file depends on these structs and callbacks to connect VFS operations, transport, authentication, caching, reconnect, and dialect-specific behavior.
- Risks/study notes: `struct smb_version_operations` is the architectural seam for SMB1/2/3 specialization. The large number of bitflags, refcounts, and locks makes the lock-order comment block especially important; it is effectively part of the implementation contract.
