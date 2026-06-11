## `sources/bpf-next/fs/proc/inode.c`
- Purpose: core procfs inode and regular-file plumbing. It allocates/frees `struct proc_inode`, defines `proc_sops`, maps `proc_dir_entry` metadata into VFS inodes via `proc_get_inode()`, and wraps `proc_ops` callbacks for read/write/ioctl/mmap/open/release.
- Important symbols/config: `proc_alloc_inode()`, `proc_free_inode()`, `proc_evict_inode()`, `proc_invalidate_siblings_dcache()`, `use_pde()/unuse_pde()`, `proc_entry_rundown()`, `proc_reg_open()/proc_reg_release()`, and the `proc_reg_*` / `proc_iter_*` `file_operations` tables. `CONFIG_COMPAT` selects compat ioctl tables.
- Dependencies/integration: depends on `internal.h` types (`proc_inode`, `proc_dir_entry`, `pde_opener`) plus pid/sysctl eviction hooks from other procfs code. `proc_get_inode()` is the bridge from procfs metadata to VFS mode/iops/fops.
- Risks/study notes: lifetime handling is the hard part. Non-permanent PDEs use `in_use` refcounting plus opener tracking so module unload/remove can force `->release`. `proc_invalidate_siblings_dcache()` mixes RCU, superblock active refs, and alias invalidation; bugs here would be stale dentries or use-after-free.

## `sources/bpf-next/fs/proc/internal.h`
- Purpose: internal procfs ABI between procfs source files. Defines `struct proc_dir_entry`, `struct proc_inode`, `struct pde_opener`, helpers like `PROC_I()`, `PDE()`, and many externs.
- Important symbols/config: PDE flags helpers (`pde_is_permanent`, `pde_has_proc_read_iter`, `pde_force_lookup`), allocation sizing (`SIZEOF_PDE`, `SIZEOF_PDE_INLINE_NAME`), process-entry constants (`FIRST_PROCESS_ENTRY`, `PROC_NUMBUF`), and mapcount helpers gated by `CONFIG_PAGE_MAPCOUNT`.
- Dependencies/integration: pulls in proc, task, MM, namespace, and refcount/spinlock APIs. This header is the shared contract used by `inode.c`, `root.c`, `proc_sysctl.c`, `task_mmu.c`, `proc_net.c`, and others.
- Risks/study notes: `proc_dir_entry` is procfs’ central mutable object; fields like `in_use`, `refcnt`, `pde_openers`, and `subdir` drive lifetime and lookup semantics. The many `extern` declarations show procfs is split by feature area rather than a strict object boundary.

## `sources/bpf-next/fs/proc/interrupts.c`
- Purpose: registers `/proc/interrupts` as a seq_file over IRQ indices.
- Important symbols/config: `int_seq_start/next/stop`, `int_seq_ops`, `proc_interrupts_init()`, `fs_initcall`. Output rendering is delegated to external `show_interrupts`.
- Dependencies/integration: depends on generic seq_file helpers and IRQ core (`irq_get_nr_irqs()`); `proc_create_seq()` wires it into procfs.
- Risks/study notes: minimal local logic. The main detail is that sequence positions run from `0` through `irq_get_nr_irqs()`, so the show callback must interpret position `0` correctly if it emits headers.

## `sources/bpf-next/fs/proc/kcore.c`
- Purpose: implements `/proc/kcore`, an ELF-formatted live kernel memory image with headers, notes, and segment-backed reads from vmalloc, RAM, text, and optional module/vmemmap ranges.
- Important symbols/config: `kclist_head`, `kcore_nphdr`, `kcore_data_offset`, `register_mem_pfn_is_ram()`, `kclist_add()`, `kcore_update_ram()`, `read_kcore_iter()`, `open_kcore()`, `kcore_proc_ops`. Config branches include `CONFIG_HIGHMEM`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_ARCH_PROC_KCORE_TEXT`, and module support.
- Dependencies/integration: uses ELF/core dump structs, memory-hotplug notifier, page-offline coordination, VMCOREINFO note data, and procfs permanent-entry plumbing. `open_kcore()` enforces `CAP_SYS_RAWIO` and lockdown via `security_locked_down(LOCKDOWN_KCORE)`.
- Risks/study notes: high-risk file for security and robustness. Reads cross raw kernel memory, so access checks, sparse/hole handling, and fallback-to-zero behavior matter. Hotplug races are handled by `kclist_lock` and `kcore_need_update`, but segment snapshots are still inherently dynamic.

## `sources/bpf-next/fs/proc/kmsg.c`
- Purpose: exposes kernel log consumption via `/proc/kmsg`.
- Important symbols/config: `kmsg_open/release/read/poll`, `kmsg_proc_ops`, `proc_kmsg_init()`. The entry is marked permanent through `PROC_ENTRY_PERMANENT`.
- Dependencies/integration: all operations forward to `do_syslog(..., SYSLOG_FROM_PROC)` and use `log_wait` for poll.
- Risks/study notes: semantics are entirely tied to syslog internals. Nonblocking read returns `-EAGAIN` when unread size is zero; poll readiness is based on unread log size, not file position.

## `sources/bpf-next/fs/proc/loadavg.c`
- Purpose: implements `/proc/loadavg`.
- Important symbols/config: `loadavg_proc_show()`, `proc_loadavg_init()`, `pde_make_permanent()`. Reads `get_avenrun()`, `nr_running()`, `nr_threads`, and pid namespace IDR cursor.
- Dependencies/integration: uses seq_file and procfs single-entry helper `proc_create_single()`.
- Risks/study notes: output mixes global scheduler counters with current task’s active pid namespace cursor. The last field is derived as `idr_get_cursor(...) - 1`, so study namespace semantics if output interpretation matters.

## `sources/bpf-next/fs/proc/meminfo.c`
- Purpose: implements `/proc/meminfo` by aggregating systemwide MM and VM statistics.
- Important symbols/config: `show_val_kb()`, `meminfo_proc_show()`, weak `arch_report_meminfo()`, `proc_meminfo_init()`. Many `#ifdef`s gate extra fields: `CONFIG_HIGHMEM`, `CONFIG_ZSWAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_CMA`, `CONFIG_UNACCEPTED_MEMORY`, `CONFIG_MEMORY_FAILURE`.
- Dependencies/integration: depends on `si_meminfo`, `si_swapinfo`, vmstat counters, hugetlb reporting, zswap, CMA, and architecture hook output.
- Risks/study notes: mostly formatting and counter selection. Several values are synthesized from multiple counters (`Cached`, `KReclaimable`, slab totals), so consumers should treat the file as a point-in-time summary, not a transactionally consistent snapshot.

## `sources/bpf-next/fs/proc/namespaces.c`
- Purpose: implements `/proc/<pid>/ns` directory lookup, iteration, readlink, and symlink traversal for task namespaces.
- Important symbols/config: `ns_entries[]` gated by namespace configs, `proc_ns_get_link()`, `proc_ns_readlink()`, `proc_ns_instantiate()`, `proc_ns_dir_readdir()`, `proc_ns_dir_lookup()`, exported inode/file op tables.
- Dependencies/integration: depends on `proc_pid_make_inode()`, `pid_update_inode()`, `ptrace_may_access()`, `ns_get_path()`, `ns_get_name()`, and pid dentry ops. Each namespace entry is represented as a task-specific proc symlink.
- Risks/study notes: access control is central. Both traversal and readlink require ptrace-style permission checks, and lookup names are matched against the static `ns_entries` table only.

## `sources/bpf-next/fs/proc/nommu.c`
- Purpose: NOMMU-only `/proc/maps` implementation for the global `vm_region` tree, not per-process VMAs.
- Important symbols/config: `nommu_region_show()`, seq ops over `nommu_region_tree`, `proc_nommu_init()`. Registered with `proc_create_seq("maps", ...)`.
- Dependencies/integration: uses `nommu_region_sem`, `vm_region`, and file/path helpers. This is separate from per-task `task_nommu.c`.
- Risks/study notes: semantics differ sharply from MMU builds: it lists kernel-known regions in a flat global tree. Output permissions include uppercase `S`/lowercase `s` distinction for shared mappings.

## `sources/bpf-next/fs/proc/page.c`
- Purpose: implements physical-page monitoring files such as `/proc/kpagecount`, `/proc/kpageflags`, and optional `/proc/kpagecgroup`.
- Important symbols/config: `kpage_read()`, `stable_page_flags()`, `kpagecount_proc_ops`, `kpageflags_proc_ops`, optional `kpagecgroup_proc_ops`. `get_max_dump_pfn()` uses `CONFIG_SPARSEMEM`; cgroup file is gated by `CONFIG_MEMCG`.
- Dependencies/integration: depends on page snapshot helpers, folio mapcount helpers from `internal.h`, MM/page-flag APIs, and `mem_lseek`.
- Risks/study notes: exported data is ABI-like and heavily bit-encoded. `stable_page_flags()` intentionally synthesizes user-visible flags rather than exposing raw kernel bits; maintaining bit meanings is compatibility-sensitive.

## `sources/bpf-next/fs/proc/proc_net.c`
- Purpose: procfs support for network-namespace-specific files and `/proc/<pid>/net`.
- Important symbols/config: `seq_open_net()`, `single_open_net()`, `proc_create_net_data*()`, `proc_create_net_single*()`, `get_proc_task_net()`, per-net init/exit, `proc_net_init()`. `pde_force_lookup()` is applied to network entries.
- Dependencies/integration: bridges procfs with `struct net`, seq_file private state, per-net subsystem registration, and task nsproxy lookup. `/proc/net` is symlinked to `self/net`, while `/proc/<pid>/net` resolves through the target task’s net namespace.
- Risks/study notes: namespace lifetime handling matters: entries pin `struct net` on open and release it on close. The force-lookup flag exists because `/proc/net` content can change under namespace switching.

## `sources/bpf-next/fs/proc/proc_sysctl.c`
- Purpose: full `/proc/sys` implementation: registration, tree management, lookup/readdir, permission checks, read/write dispatch, dentry invalidation, and boot-time `sysctl.*` command-line processing.
- Important symbols/config: registration path (`__register_sysctl_table`, `register_sysctl_sz`, `unregister_sysctl_table`), tree ops (`find_entry`, `insert_header`, `get_subdir`, `sysctl_follow_link`), file ops (`proc_sys_read/write/poll`), and boot helpers (`do_sysctl_args`, `process_sysctl_arg`). `sysctl_lock` serializes tree mutation/use counts.
- Dependencies/integration: tightly coupled to `struct ctl_table_header`, RB-tree directory nodes, procfs inode lifetime hooks, BPF cgroup sysctl hook, and proc temporary mount logic for kernel command line application.
- Risks/study notes: this is one of procfs’ most concurrency-sensitive files. It combines registration reference counts (`count`, `nreg`, `used`), RCU-delayed freeing, dcache invalidation for duplicate names across namespaces, and symlink-like aliasing between sysctl sets.

## `sources/bpf-next/fs/proc/proc_tty.c`
- Purpose: builds `/proc/tty` subtree and per-driver proc entries, plus `/proc/tty/drivers` and `/proc/tty/ldiscs`.
- Important symbols/config: `show_tty_range()`, `show_tty_driver()`, seq ops over `tty_drivers`, `proc_tty_register_driver()`, `proc_tty_unregister_driver()`, `proc_tty_init()`.
- Dependencies/integration: depends on global tty driver list, `tty_mutex`, driver `ops->proc_show`, and procfs mkdir/create helpers.
- Risks/study notes: `/proc/tty/driver` directory is intentionally mode-restricted to user-read/execute only; the comment calls out serial timing side-channel risk. Driver-specific proc entries are created only if the driver supplies `proc_show`.

## `sources/bpf-next/fs/proc/root.c`
- Purpose: procfs filesystem root implementation: mount option parsing, superblock creation/reconfiguration, root inode behavior, and top-level proc subtree initialization.
- Important symbols/config: `struct proc_fs_context`, mount params `gid/hidepid/subset/pidns`, `proc_fill_super()`, `proc_reconfigure()`, `proc_root_init()`, root lookup/readdir ops, and static `proc_root` PDE.
- Dependencies/integration: ties together caches (`proc_init_kmemcache()`), pid namespace ownership, `/proc/self`, `/proc/thread-self`, `/proc/sys`, `/proc/net`, tty, and filesystem registration. `CONFIG_PID_NS` adds `pidns=` mount handling.
- Risks/study notes: mount semantics are subtle. `hidepid` accepts numeric or string values; `pidns=` cannot reconfigure an existing mount. `proc_fill_super()` builds procfs from the static `proc_root` PDE, so top-level registration order in `proc_root_init()` matters.

## `sources/bpf-next/fs/proc/self.c`
- Purpose: creates `/proc/self` as a dynamic symlink to the current task’s TGID in the mount’s pid namespace.
- Important symbols/config: `proc_self_get_link()`, `proc_setup_self()`, `proc_self_init()`, global `self_inum`.
- Dependencies/integration: uses `proc_pid_ns(inode->i_sb)`, `task_tgid_nr_ns()`, delayed-call cleanup via `kfree_link`, and mount setup from `root.c`.
- Risks/study notes: allocation uses `GFP_ATOMIC` when `dentry == NULL`, matching RCU/pathwalk constraints for `->get_link`. The generated path is numeric only and namespace-relative.

## `sources/bpf-next/fs/proc/softirqs.c`
- Purpose: implements `/proc/softirqs`.
- Important symbols/config: `show_softirqs()`, `proc_softirqs_init()`, permanent PDE marker via `pde_make_permanent()`.
- Dependencies/integration: reads `softirq_to_name[]` and per-CPU `kstat_softirqs_cpu()`, then emits a CPU-column table using seq_file.
- Risks/study notes: simple formatting code; output width is tied to `for_each_possible_cpu`, so offline CPUs still appear.

## `sources/bpf-next/fs/proc/stat.c`
- Purpose: implements `/proc/stat`, including aggregate/per-CPU time accounting, IRQ totals, boot time, process counters, and softirq totals.
- Important symbols/config: `get_idle_time()`, `get_iowait_time()`, `show_all_irqs()`, `show_stat()`, `stat_open()`, `stat_proc_ops`. `arch_irq_stat_cpu()` / `arch_irq_stat()` are weak fallback macros.
- Dependencies/integration: pulls from `kernel_cpustat`, NO_HZ helpers, IRQ enumeration, time namespaces (`timens_sub_boottime`), and scheduler counters.
- Risks/study notes: values are snapshot-based and stitched from many counters. `stat_open()` pre-sizes the seq buffer using online CPU count plus IRQ count, which is a performance detail worth noting for large systems.

## `sources/bpf-next/fs/proc/task_mmu.c`
- Purpose: major MMU task-memory proc implementation: `/proc/<pid>/{maps,smaps,smaps_rollup,numa_maps,clear_refs,pagemap}` plus helpers for `status/statm` style memory accounting.
- Important symbols/config: `task_mem()`, `task_vsize()`, `task_statm()`, VMA iteration machinery (`m_start/m_next/m_stop`), `proc_pid_maps_operations`, smaps walkers, `do_procmap_query()`/`PROCMAP_QUERY` ioctl, `clear_refs_write()`, `pagemap_read()`, `PAGEMAP_SCAN` ioctl. Feature coverage depends on `CONFIG_NUMA`, `CONFIG_PER_VMA_LOCK`, `CONFIG_PROC_PAGE_MONITOR`, THP/HUGETLB/userfaultfd configs.
- Dependencies/integration: deeply coupled to MM walkers, folios, soft-dirty, uffd-wp, build IDs, mmu notifiers, VMA naming, hugetlb, shmem, and procfs task access helpers from `internal.h`.
- Risks/study notes: this is the densest ABI surface in the set. Many user-visible bit layouts and ioctl structs are encoded here; locking strategy changes between per-VMA lock and `mmap_lock` fallback are critical for correctness and scalability.

## `sources/bpf-next/fs/proc/task_nommu.c`
- Purpose: NOMMU counterparts for per-task memory accounting and `/proc/<pid>/maps`.
- Important symbols/config: NOMMU `task_mem()`, `task_vsize()`, `task_statm()`, `nommu_vma_show()`, `proc_pid_maps_operations`.
- Dependencies/integration: uses `proc_mem_open()`, VMA iterator, task/mm pinning, and NOMMU-specific sharing heuristics (`is_nommu_shared_mapping`, `vm_region`).
- Risks/study notes: accounting is approximate and split into “shared” vs “non-shared” bytes rather than RSS/PSS-style data. Unlike MMU code, iteration state uses VMA start addresses directly and terminates with `-1UL`.

## `sources/bpf-next/fs/proc/thread_self.c`
- Purpose: creates `/proc/thread-self` as a symlink to `<tgid>/task/<pid>` in the active pid namespace.
- Important symbols/config: `proc_thread_self_get_link()`, `proc_setup_thread_self()`, `proc_thread_self_init()`, `thread_self_inum`.
- Dependencies/integration: mirrors `self.c` but includes both TGID and TID. Uses delayed free of formatted path buffer.
- Risks/study notes: buffer sizing is explicit (`10 + 6 + 10 + 1`) for decimal IDs plus `/task/`; same RCU-aware allocation pattern as `/proc/self`.

## `sources/bpf-next/fs/proc/uptime.c`
- Purpose: implements `/proc/uptime`.
- Important symbols/config: `uptime_proc_show()`, `proc_uptime_init()`, permanent PDE marking. Aggregates idle time from `get_idle_time()` per CPU and uptime from boottime.
- Dependencies/integration: reuses `get_idle_time()` from `stat.c`, and adjusts boottime with time namespaces via `timens_add_boottime()`.
- Risks/study notes: the second field is summed idle time across CPUs, not wall-clock idle duration. Time namespace adjustment applies to uptime output but not to CPU idle accumulation.

## `sources/bpf-next/fs/proc/util.c`
- Purpose: tiny utility parser for converting a qstr name to an unsigned integer process ID-like value.
- Important symbols/config: `name_to_int()`.
- Dependencies/integration: used by proc lookup paths that parse numeric directory names. Rejects leading-zero multi-digit names, non-digits, and overflow.
- Risks/study notes: returns `~0U` on failure, so callers must treat that as sentinel and not a valid ID.

## `sources/bpf-next/fs/proc/version.c`
- Purpose: implements `/proc/version`.
- Important symbols/config: `version_proc_show()`, `proc_version_init()`, permanent PDE marker.
- Dependencies/integration: formats `linux_proc_banner` with `utsname()->sysname/release/version`.
- Risks/study notes: very small file; output format stability is effectively inherited from `linux_proc_banner`, not from local logic.
