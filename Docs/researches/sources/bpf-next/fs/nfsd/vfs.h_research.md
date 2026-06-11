# Research: sources/bpf-next/fs/nfsd/vfs.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/vfs.h`
Purpose: public interface for the NFSD VFS shim. It defines permission/open intent bits, attribute transport helpers, and prototypes for the operations implemented in `vfs.c`.

Important symbols/configuration: `NFSD_MAY_*` flags are core; low bits intentionally mirror Linux `MAY_{READ,WRITE,EXEC}` for `inode_permission`, while higher bits encode NFSD-specific semantics like `OWNER_OVERRIDE`, `NOT_BREAK_LEASE`, `READ_IF_EXEC`, `64BIT_COOKIE`, and tracing-only `LOCALIO`. `struct nfsd_attrs` bundles `iattr`, security label, and POSIX ACL inputs plus per-suboperation error slots. Inline helpers `nfsd_attrs_free` and `nfsd_attrs_valid` encode expected lifecycle and validation.

Dependencies/integration: includes kernel VFS/ACL types plus NFSD types from `nfsfh.h` and `nfsd.h`. This header is the contract consumed by the rest of NFSD for namespace ops, I/O, xattrs, permission checks, and NFSv4.2 copy/fallocate helpers.

Risks: the flag values are semantic ABI within NFSD; `nfsd_permission` depends on the low-bit aliasing with Linux `MAY_*`, so changing these constants would be dangerous. `nfsd_attrs_valid` treats non-empty label or ACL pointers as meaningful even if `ia_valid` is zero, which is easy to miss. Several functions return `__be32` protocol status instead of `int`, so callers must not mix kernel errno handling with NFS status handling.

Study notes: treat this as the vocabulary for `vfs.c`. Understanding the permission bits first makes the rest of the file operations easier to reason about.
