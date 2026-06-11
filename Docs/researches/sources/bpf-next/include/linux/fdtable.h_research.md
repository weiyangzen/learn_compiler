# Research: sources/bpf-next/include/linux/fdtable.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fdtable.h`
- Purpose: core file-descriptor table internals behind `struct files_struct`.
- Important symbols: `struct fdtable`, `struct files_struct`, `files_fdtable()`, `files_lookup_fd_raw()`, `files_lookup_fd_locked()`, `close_on_exec()`, and exported lifecycle/dup/iterate functions.
- Dependencies/integration: ties together RCU, spinlocks, speculative-execution hardening (`array_index_mask_nospec`), VFS `struct file`, and process fd-table sharing/duplication.
- Risks/study notes: concurrency rules are central. `files_lookup_fd_raw()` deliberately masks out-of-bounds speculative access and may read slot 0 then mask the result. `files_struct` is cacheline-partitioned into read-mostly and write-heavy regions.
