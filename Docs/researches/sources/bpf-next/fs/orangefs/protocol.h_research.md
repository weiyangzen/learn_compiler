# Research: sources/bpf-next/fs/orangefs/protocol.h

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/protocol.h`
- Purpose: core OrangeFS kernel/userspace protocol and ABI header: object handles, attr flags/masks, errno encoding, xattr limits, ioctl numbers, request-related constants, and shared structs.
- Important symbols: `struct orangefs_khandle`, `struct orangefs_object_kref`, `struct ORANGEFS_sys_attr_s`, ORANGEFS error-bit macros, permission bits, attr masks like `ORANGEFS_ATTR_SYS_ALL_NOHINT`, ioctl enum values, `ORANGEFS_KERNEL_PROTO_VERSION`.
- Dependencies/integration: included broadly by OrangeFS implementation files; defines fixed-width values used by request/response structs in `upcall.h` and by error decoding in `orangefs-utils.c`.
- Risks/study notes: ABI stability is a dominant concern here; comments explicitly call out 32/64-bit compatibility and structure sizing; `ORANGEFS_khandle_cmp()` assumes the bytewise ordering noted in the comment; `ORANGEFS_sys_attr_s` still contains native pointers, so any cross-boundary use of that struct needs careful companion sanitization.
