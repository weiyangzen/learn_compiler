# Research: sources/bpf-next/fs/nsfs.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/nsfs.c`
Implements the `nsfs` pseudo-filesystem that exposes namespace objects as dentries/files and supports namespace-related ioctls plus exportfs file-handle encoding/decoding. Important symbols are `ns_file_operations`, `ns_ioctl()`, `ns_get_path*()`, `open_namespace()`, `copy_ns_info_to_user()`, `nsfs_encode_fh()`, `nsfs_fh_to_dentry()`, `nsfs_export_operations`, and `nsfs_init()`. Dependencies span proc namespace ops, stashed dentries/path helpers, exportfs, permission checks for namespace visibility, and extensible ioctl validation for mount-namespace iteration/info structs. Integration role is both VFS exposure and binary-tooling/ABI support: it makes namespace file handles stable enough for lookup/open and exposes namespace IDs and relationships to userspace. Risky areas are permission gating in fh decoding and ioctls, namespace liveness/reactivation races, and extensible ioctl size/version rules.
