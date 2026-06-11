# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/mount.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/mount.h`
- Purpose: mount-related UAPI header spanning classic `MS_*` mount flags and newer mount API structures/flags for `open_tree`, `move_mount`, `fsopen/fsconfig/fsmount`, `mount_setattr`, `statmount`, and `listmount`.
- Important symbols/configuration: classic `MS_*` flags and `MS_RMT_MASK`; `OPEN_TREE_*`, `MOVE_MOUNT_*`, `FSOPEN_CLOEXEC`, `enum fsconfig_command`; `MOUNT_ATTR_*` with `struct mount_attr`; `struct statmount`, `struct mnt_id_req`, and `STATMOUNT_*` selection bits.
- Dependencies: includes `linux/types.h`; `OPEN_TREE_CLOEXEC` uses `O_CLOEXEC`, so inclusion order/context matters.
- Integration role: canonical definitions for mount syscalls and mount-info query syscalls; for perf trace beautifiers this supplies names for flags, commands, and layout of returned metadata structures.
- Risks: there are multiple generations of mount API in one file, and some flags are kernel-internal or only valid for specific syscalls. `statmount` is explicitly mask-/buffer-size-driven, so decoders and callers must honor selected-field semantics and string-offset conventions.
- Study notes: separate legacy `mount(2)` flags from the fd-based mount API; `statmount`/`listmount` are structured-query interfaces more like `statx` than older text-based mount inspection.
