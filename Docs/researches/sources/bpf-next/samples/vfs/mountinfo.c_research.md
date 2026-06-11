# Research: sources/bpf-next/samples/vfs/mountinfo.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/mountinfo.c`
- Purpose: userspace tool that reconstructs `/proc/self/mountinfo`-style output using new mount APIs: `pidfd_open`, `PIDFD_GET_MNT_NAMESPACE`, `listmount()`, and `statmount()`.
- Important symbols: local syscall wrappers `statmount()` and `listmount()`, formatting helpers `show_mnt_attrs()`, `show_propagation()`, `show_sb_flags()`, and traversal functions `dump_mountinfo()` / `dump_mounts()`.
- Dependencies/integration: relies on `samples-vfs.h` for UAPI structs/constants and raw syscall numbers. Optional `-r` iterates namespace tree via `NS_MNT_GET_NEXT`; `-e` prepends namespace/mount IDs in extended format.
- Risks/study notes: uses fixed `STATMOUNT_BUFSIZE` and `MAXMOUNTS`; oversized mount metadata or very large namespace lists require repeated `listmount()` pagination but not dynamic `statmount()` growth. `__NR_pidfd_open` fallback is `-1`, so older libc/kernel combos fail at runtime rather than compile time.
