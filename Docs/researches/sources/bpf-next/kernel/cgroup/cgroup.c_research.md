# Research: sources/bpf-next/kernel/cgroup/cgroup.c

Source group: `group-003908-b9be8b431a12`
Grouped report: `Docs/researches/groups/group-003908-b9be8b431a12_research.md`

## `sources/bpf-next/kernel/cgroup/cgroup.c`
- Purpose: cgroup core implementation for hierarchy/root setup, css lifecycle, task membership, migration, kernfs file plumbing, mount/reconfigure paths, and v1/v2 behavioral differences.
- Important symbols: global locks `cgroup_mutex` and `css_set_lock`; default root `cgrp_dfl_root`; subsystem tables `cgroup_subsys[]`, `cgroup_subsys_name[]`, and static keys; css-set machinery `init_css_set`, `find_css_set()`, `compare_css_sets()`, `css_set_move_task()`; control propagation `cgroup_apply_control*()`; destruction pipeline `kill_css_sync()`, `kill_css_finish()`, `css_release_work_fn()`, `css_free_rwork_fn()`.
- Configuration gates: `CONFIG_PSI` adds pressure files and feature toggle parsing; `CONFIG_CGROUP_SCHED` adds extra/local stat hooks; `CONFIG_CPUSETS_V1` exposes legacy cpuset fs type handling; `CONFIG_PREEMPT_RT` changes task-dead handling to deferred `irq_work`; `CONFIG_SOCK_CGROUP_DATA` wires socket ownership; `CONFIG_SYSFS` exports delegatable/features sysfs metadata.
- Dependencies/integration: tightly coupled to `kernfs`, `percpu_ref`, `idr`, RCU, workqueues, namespace handling, BPF cgroup storage, PSI, freezer, scheduler hooks, and per-subsystem callbacks (`css_alloc/free/online/offline`, `attach`, `can_attach`, `fork`, `exit`, `release`, `bind`).
- Integration role: this is the central coordinator that turns subsystem implementations into mounted cgroup filesystems, manages v2 interface files (`cgroup.procs`, `cgroup.subtree_control`, `cgroup.type`, stats, freeze/kill/pressure), and keeps task-to-css_set mappings consistent across fork/exit/migrate/rebind.
- Risks: correctness depends on strict lock ordering and async teardown sequencing; many paths rely on RCU visibility plus delayed work, so races around dead/offlining csses are easy to break; migration must preserve all-or-nothing semantics across subsystem `can_attach()`/`attach()`; controller rebind/control propagation can partially fail and require rollback; namespace-delegation checks are subtle and security-relevant.
- Study notes: trace the main flows in this order: `cgroup_init*()` boot setup, `cgroup_setup_root()`/`rebind_subsystems()`, `find_css_set()` + migration helpers, `cgroup_subtree_control_write()` -> `cgroup_apply_control()`, `cgroup_mkdir()`/`cgroup_rmdir()`, then the css destruction chain from `cgroup_destroy_locked()` through `css_release_work_fn()`.
