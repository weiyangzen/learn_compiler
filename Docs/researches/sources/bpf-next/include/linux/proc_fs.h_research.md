# Research: sources/bpf-next/include/linux/proc_fs.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/proc_fs.h`
Purpose: public procfs creation/removal API plus proc inode operation types and proc mount/superblock metadata. Important symbols are `struct proc_ops`, `struct proc_fs_info`, `proc_create*`, `proc_mkdir*`, `proc_remove`, `pde_data()`, networking-oriented proc creation helpers, and `proc_net_mkdir()`, with large `CONFIG_PROC_FS` stub coverage. Integration spans VFS, seq_file, net, pid namespaces, BPF iterators, and arch hooks; risks are lifetime/removal mismatches, mandatory `proc_lseek` expectations unless using nonseekable helpers, and stub paths where helper calls silently become `NULL`/no-op.
