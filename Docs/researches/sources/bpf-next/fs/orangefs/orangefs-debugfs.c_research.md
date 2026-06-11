# Research: sources/bpf-next/fs/orangefs/orangefs-debugfs.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-debugfs.c`
- Purpose: debugfs control surface for OrangeFS kernel/client debug masks and keyword help text.
- Important symbols: `orangefs_debugfs_init()`, `orangefs_prepare_debugfs_help_string()`, `orangefs_debug_write()`, `orangefs_debugfs_new_client_mask()`, `orangefs_debugfs_new_client_string()`, `orangefs_debugfs_new_debug()`.
- Dependencies: debugfs, seq_file, OrangeFS `PARAM` ops for pushing client mask changes, and debug mask definitions from `orangefs-debug.h`.
- Integration role: exposes `/sys/kernel/debug/orangefs/{debug-help,kernel-debug,client-debug}` and converts between human keyword lists and bitmasks for both kernel and userspace daemon logging.
- Risks: client keyword tables are learned dynamically from userspace and only initialized after the client starts; string parsing is permissive and silently ignores unknown tokens; shared state uses coarse mutexes and global buffers.
- Study notes: kernel and client masks are handled differently: kernel mask is local state, client mask update requires a service operation carrying two 64-bit mask values.
