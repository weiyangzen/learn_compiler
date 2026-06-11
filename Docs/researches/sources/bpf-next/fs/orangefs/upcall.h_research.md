# Research: sources/bpf-next/fs/orangefs/upcall.h

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/upcall.h`
- Purpose: sanitized upcall ABI definitions for kernel-to-userspace OrangeFS requests.
- Important symbols: per-op request structs like `orangefs_getattr_request_s`, `orangefs_setxattr_request_s`, `orangefs_fs_mount_request_s`; `enum orangefs_param_request_op`; top-level `struct orangefs_upcall_s`.
- Dependencies/integration: `service_operation()` and OrangeFS op allocation/fill paths populate these layouts; request union members match `op->upcall.req.*` accesses throughout the OrangeFS code.
- Risks/study notes: explicit padding fields show this header is trying to freeze layout across architectures; the request union is central to op-type dispatch and must stay aligned with the operation enum definitions elsewhere; embedded `ORANGEFS_sys_attr_s` brings pointer-bearing fields into request structs, so compatibility depends on the surrounding sanitization discipline.
