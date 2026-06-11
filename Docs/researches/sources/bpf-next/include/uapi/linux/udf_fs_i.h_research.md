# Research: sources/bpf-next/include/uapi/linux/udf_fs_i.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/udf_fs_i.h`
Small UDF filesystem ioctl header. It defines `UDF_GETEASIZE`, `UDF_GETEABLOCK`, `UDF_GETVOLIDENT`, and `UDF_RELOCATE_BLOCKS` as exported ioctls. Integration is with userspace filesystem tools talking to UDF inodes/devices. Risk is old-style weakly typed ioctl payloads (`void *`, `long`) that require callers to know external semantics.
