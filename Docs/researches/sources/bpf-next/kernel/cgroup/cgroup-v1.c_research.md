# Research: sources/bpf-next/kernel/cgroup/cgroup-v1.c

Source group: `group-003907-67ccad8590c1`
Grouped report: `Docs/researches/groups/group-003907-67ccad8590c1_research.md`

## `sources/bpf-next/kernel/cgroup/cgroup-v1.c`
Purpose: legacy cgroup v1 hierarchy implementation: mount/remount parsing, v1 core files, task migration helpers, pidlist caching for `tasks`/`cgroup.procs`, release-agent support, proc stats, and boot-parameter handling.

Important symbols/configuration:
- Boot/runtime toggles:
  - `cgroup_no_v1_mask`, `cgroup_no_v1_named` from `__setup("cgroup_no_v1=", ...)`.
  - `proc_show_all` from `__setup("cgroup_v1_proc=", ...)`.
  - `CGROUP_PIDLIST_DESTROY_DELAY` controls delayed pidlist cache destruction.
- Migration helpers:
  - `cgroup_attach_task_all()` mirrors one task’s cgroup placement across all roots.
  - `cgroup_transfer_tasks()` migrates all tasks from one v1 cgroup to another using `DEFINE_CGROUP_MGCTX`.
- PID list cache:
  - `struct cgroup_pidlist` stores namespace-specific cached sorted PID/TGID arrays.
  - `cgroup_pidlist_find_create()`, `pidlist_array_load()`, and seq_file ops implement shared cached reads for `tasks` and `cgroup.procs`.
- File interface:
  - `cgroup1_base_files[]` defines v1 control files and hooks.
  - `__cgroup1_procs_write()` enforces attach permissions using file-open creds and target task creds.
  - `cgroup_release_agent_write/show()`, `notify_on_release` read/write, and `clone_children` read/write expose legacy root/cgroup knobs.
- Mount/remount:
  - `cgroup1_fs_parameters[]`, `cgroup1_parse_param()`, `check_cgroupfs_options()`, `cgroup1_root_to_use()`, `cgroup1_get_tree()`, `cgroup1_reconfigure()`.
  - `cgroup1_kf_syscall_ops` wires legacy rename/show/mkdir/rmdir/show_path behavior into kernfs.
- Other exported/visible functionality:
  - `proc_cgroupstats_show()` renders `/proc/cgroups`.
  - `cgroupstats_build()` fills task state counters for userspace.
  - `cgroup1_check_for_release()` and `cgroup1_release_agent()` implement userspace release notifications.
  - `task_get_cgroup1()` looks up a task’s cgroup by v1 hierarchy ID.

Dependencies:
- Depends heavily on cgroup core helpers from `cgroup-internal.h`, kernfs, seq_file, workqueues, task iteration, namespace APIs, mount/fs parsing, and userspace helper execution.
- Trace integration uses `trace/events/cgroup.h` and the `TRACE_CGROUP_PATH` helper.
- Permission checks depend on capability helpers from `kernel/capability.c` via `file_ns_capable()` and `capable()`.

Integration role:
- Supplies the full legacy-hierarchy behavior behind cgroup v1 mounts and procfs visibility.
- Connects user-facing v1 file operations to core cgroup migration, reference, and root-management logic.
- Acts as the compatibility layer beside the default v2 hierarchy (`cgrp_dfl_root`).

Risks:
- PID list caching is a performance workaround with intentionally stale windows; reads are sorted and stable per snapshot, not globally live.
- `cgroup_pidlist_start()` returns `ERR_PTR(ret)` while holding `pidlist_mutex`; correctness depends on seq_file stop/unwind behavior and is worth checking alongside callers.
- Release agent execution launches userspace helper asynchronously and races intentionally with later cgroup repopulation or child creation.
- Remount behavior is deprecated for option changes and tightly constrained; mismatched flags/names or populated hierarchies fail.
- Mount option parsing mixes legacy controller names, `all`, `none`, `name=`, and cpuset-specific `noprefix`, so invalid combinations are easy to hit.

Study notes:
- The pidlist machinery explains why v1 `tasks` and `cgroup.procs` are more complex than simple iterators: ordering guarantees are namespace-relative and shared across readers.
- `cgroup1_root_to_use()` is the key mount selection routine: it either reuses an existing matching hierarchy or creates a new one, but only in the initial cgroup namespace.
- Many paths explicitly exclude `cgrp_dfl_root`, showing where v1 and v2 diverge operationally.
