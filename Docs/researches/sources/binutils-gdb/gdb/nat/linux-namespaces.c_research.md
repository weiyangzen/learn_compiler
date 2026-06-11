# Research: sources/binutils-gdb/gdb/nat/linux-namespaces.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-namespaces.c`
- Purpose: Linux namespace utilities plus a dedicated mount-namespace helper process that performs filesystem operations when `setns` is needed but the main process is multithreaded.
- Important symbols/configuration: namespace discovery (`linux_ns_get_namespace`, `linux_ns_same`), message protocol enums `mnsh_msg_type`, async-signal-safe socket send/recv helpers, helper lifecycle (`linux_mntns_get_helper`, `mnsh_main`, `mnsh_maybe_mourn_peer`), and exported mount-namespace operations `linux_mntns_lstat/open_cloexec/unlink/readlink`.
- Dependencies/integration: uses `/proc/<pid>/ns/*`, `setns` or `__NR_setns`, UNIX socketpairs with `SCM_RIGHTS`, `fork`, and debug printing controlled by `debug_linux_namespaces`.
- Risks/study notes: the helper is explicitly constrained to async-signal-safe code because it is forked from a potentially multithreaded process. Protocol mismatch is treated as internal error. Namespace switching also tries user namespace first to improve privilege compatibility.
