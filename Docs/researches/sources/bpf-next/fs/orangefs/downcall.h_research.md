# Research: sources/bpf-next/fs/orangefs/downcall.h

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/downcall.h`
- Purpose: kernel-side definitions of userspace-to-kernel response payloads (“downcalls”) for OrangeFS operations.
- Important symbols: `struct orangefs_downcall_s`, per-op response structs like `orangefs_io_response`, `orangefs_getattr_response`, `orangefs_listxattr_response`, and `orangefs_readdir_response_s`.
- Dependencies: shared OrangeFS protocol types such as `orangefs_object_kref`, `ORANGEFS_sys_attr_s`, `ORANGEFS_MAX_XATTR_*`, `orangefs_khandle`.
- Integration role: ABI contract consumed by `/dev/pvfs2-req` write path and by higher-level VFS handlers after `service_operation()`.
- Risks: `trailer_buf` is a kernel pointer inside the struct, so the transport cannot blindly mirror this structure cross-ABI without higher-level framing awareness; comments note readdir trailer lives outside the base downcall.
- Study notes: `orangefs_readdir_response_s` header precedes encoded dirents described in `dir.c`, making those two files tightly coupled.
