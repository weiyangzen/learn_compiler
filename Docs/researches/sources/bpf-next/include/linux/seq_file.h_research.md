# Research: sources/bpf-next/include/linux/seq_file.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seq_file.h`
- Purpose: core sequential-file API for procfs/debugfs/sysfs-style virtual file iteration and formatted output.
- Important symbols/configuration: `struct seq_file` stores buffer state and iterator metadata; `struct seq_operations` defines `start/stop/next/show`. Key helpers include buffer access/commit, formatted printers, path escaping, single-open helpers, private-allocation helpers, list/hlist iteration helpers, and convenience macros like `DEFINE_SHOW_ATTRIBUTE` and `DEFINE_PROC_SHOW_ATTRIBUTE`.
- Dependencies/integration/risk/study notes: integrates with VFS `struct file`, procfs/proc_ops, user namespaces, and many virtual-file producers across the kernel. Risks are overflow/restart semantics (`m->count == m->size` means retry with larger buffer), iterator correctness, and macro-generated file operations hiding ownership assumptions (`THIS_MODULE`, `inode->i_private`, `pde_data`). Study `seq_operations`, `seq_open/read/lseek/release`, and single-open patterns first.
