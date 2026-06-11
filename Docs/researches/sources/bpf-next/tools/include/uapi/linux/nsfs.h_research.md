# Research: sources/bpf-next/tools/include/uapi/linux/nsfs.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/nsfs.h`
- Purpose: UAPI for namespace filesystem operations; defines `ioctl` numbers, stable struct layouts, namespace type/ID enums, and mount-namespace traversal/query ABI.
- Important symbols: `NS_GET_*` ioctls for parent/userns/type/UID/PID translation; `NS_MNT_GET_{INFO,NEXT,PREV}`; `NS_GET_MNTNS_ID` and generic `NS_GET_ID`; versioned structs `mnt_ns_info`, `nsfs_file_handle`, `ns_id_req`.
- Dependencies: `<linux/ioctl.h>` for `_IO/_IOR`, `<linux/types.h>` for fixed-width ABI fields.
- Integration role: consumed by userspace tools that introspect namespace FDs or implement new `statns(2)`/`listns(2)`-style interfaces without depending on kernel-private definitions.
- Risks: ABI consumers must set `size` correctly for versioned structs; enum values intentionally mirror `CLONE_NEW*` bit positions; `__KERNEL__`-guarded members are not for userspace.
- Study notes: `init_ns_ino` and `init_ns_id` provide stable identifiers for initial namespaces; `LISTNS_CURRENT_USER` is a sentinel, not an actual namespace ID.
