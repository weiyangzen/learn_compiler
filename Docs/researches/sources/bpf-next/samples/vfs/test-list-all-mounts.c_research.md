# Research: sources/bpf-next/samples/vfs/test-list-all-mounts.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/test-list-all-mounts.c`
- Purpose: enumerates every mount in the current and descendant mount namespaces, printing selected `statmount()` fields plus optional uid/gid idmaps.
- Important symbols: `sys_statmount()` dynamically resizes the result buffer on `EOVERFLOW`; `sys_listmount()` iterates batches of mount IDs; main loop uses `NS_MNT_GET_NEXT` to move between namespaces.
- Dependencies/integration: uses `samples-vfs.h` plus selftests `pidfd.h` wrapper for `sys_pidfd_open()`. Requests a larger `STATMOUNT_*` mask than `mountinfo.c`, including UID/GID maps.
- Risks/study notes: output is intentionally diagnostic, not `/proc`-compatible. The goto-based namespace rollover is simple but easy to misread. Dynamic buffer growth here is the safer pattern compared with fixed-size `mountinfo.c`.
