# Research: sources/bpf-next/fs/proc/internal.h

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/internal.h`
- Purpose: internal procfs ABI between procfs source files. Defines `struct proc_dir_entry`, `struct proc_inode`, `struct pde_opener`, helpers like `PROC_I()`, `PDE()`, and many externs.
- Important symbols/config: PDE flags helpers (`pde_is_permanent`, `pde_has_proc_read_iter`, `pde_force_lookup`), allocation sizing (`SIZEOF_PDE`, `SIZEOF_PDE_INLINE_NAME`), process-entry constants (`FIRST_PROCESS_ENTRY`, `PROC_NUMBUF`), and mapcount helpers gated by `CONFIG_PAGE_MAPCOUNT`.
- Dependencies/integration: pulls in proc, task, MM, namespace, and refcount/spinlock APIs. This header is the shared contract used by `inode.c`, `root.c`, `proc_sysctl.c`, `task_mmu.c`, `proc_net.c`, and others.
- Risks/study notes: `proc_dir_entry` is procfs’ central mutable object; fields like `in_use`, `refcnt`, `pde_openers`, and `subdir` drive lifetime and lookup semantics. The many `extern` declarations show procfs is split by feature area rather than a strict object boundary.
