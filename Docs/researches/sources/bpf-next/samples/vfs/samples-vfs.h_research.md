# Research: sources/bpf-next/samples/vfs/samples-vfs.h

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/samples-vfs.h`
- Purpose: compatibility header for VFS samples, defining `statmount`, `mnt_id_req`, mount-namespace ioctls, syscall numbers, and flag bits when libc/UAPI headers lag.
- Important symbols: `struct statmount` mirrors kernel ABI including trailing string table offsets; `struct mnt_ns_info` carries namespace ID/count; many `STATMOUNT_*`, `MOUNT_ATTR_*`, and `MS_*` guards backfill missing constants.
- Dependencies/integration: shared by `mountinfo.c` and `test-list-all-mounts.c`; pulls in `linux/types.h`, `sys/ioctl.h`, and `sys/syscall.h`.
- Risks/study notes: this header is ABI-sensitive by design. Any kernel-side struct layout drift will break these samples unless the definitions stay synchronized. The `die_errno()` macro assumes `fprintf`/`exit` are visible from includers.
