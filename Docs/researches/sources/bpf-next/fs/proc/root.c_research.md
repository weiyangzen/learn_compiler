# Research: sources/bpf-next/fs/proc/root.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/root.c`
- Purpose: procfs filesystem root implementation: mount option parsing, superblock creation/reconfiguration, root inode behavior, and top-level proc subtree initialization.
- Important symbols/config: `struct proc_fs_context`, mount params `gid/hidepid/subset/pidns`, `proc_fill_super()`, `proc_reconfigure()`, `proc_root_init()`, root lookup/readdir ops, and static `proc_root` PDE.
- Dependencies/integration: ties together caches (`proc_init_kmemcache()`), pid namespace ownership, `/proc/self`, `/proc/thread-self`, `/proc/sys`, `/proc/net`, tty, and filesystem registration. `CONFIG_PID_NS` adds `pidns=` mount handling.
- Risks/study notes: mount semantics are subtle. `hidepid` accepts numeric or string values; `pidns=` cannot reconfigure an existing mount. `proc_fill_super()` builds procfs from the static `proc_root` PDE, so top-level registration order in `proc_root_init()` matters.
