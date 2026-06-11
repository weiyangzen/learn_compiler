# Research: sources/bpf-next/kernel/cgroup/cgroup-internal.h

Source group: `group-003907-67ccad8590c1`
Grouped report: `Docs/researches/groups/group-003907-67ccad8590c1_research.md`

## `sources/bpf-next/kernel/cgroup/cgroup-internal.h`
Purpose: internal cgroup core header defining shared structs, helper macros, iteration patterns, and cross-file function declarations for the cgroup implementation.

Important symbols/configuration:
- `TRACE_CGROUP_PATH(...)` caches `cgroup_path()` into a shared buffer under `trace_cgroup_path_lock` before firing tracepoints; this avoids hidden lock nesting inside trace handlers.
- `struct cgroup_fs_context` is the mount/reconfigure context, including v1-specific fields like `subsys_mask`, `name`, `release_agent`, `none`, and `cpuset_clone_children`.
- `struct cgroup_file_ctx` stores per-open-file state for PSI, proc/task iteration, pidlist tracking, and peak accounting.
- `struct cgrp_cset_link` models the many-to-many relation between `struct cgroup` and `struct css_set`.
- `struct cgroup_taskset` and `struct cgroup_mgctx` capture migration-time cset/task state and preloaded destination/source sets.
- Macros: `for_each_root`, `for_each_subsys`, `CGROUP_TASKSET_INIT`, `CGROUP_MGCTX_INIT`, `DEFINE_CGROUP_MGCTX`.

Dependencies:
- Pulls in public cgroup APIs plus kernfs, workqueue, refcount, list, and fs-parameter parsing headers.
- Assumes external globals such as `cgroup_subsys[]`, `cgroup_roots`, `css_set_lock`, and `cgroup_mutex`.

Integration role:
- Shared contract between `cgroup.o`, `cgroup-v1.c`, `namespace.c`, `rstat.c`, and controller code.
- Exposes internal lifecycle operations: root setup, subtree attach/migration, proc-file write helpers, root lookup, and v1 mount parsing.

Risks:
- Several helpers rely on specific locking contracts (`lockdep_assert_held`, `__acquires`, `__releases`, RCU-safe iteration); misuse will create subtle lifetime bugs.
- `put_css_set()` has a lockless fast path and locked zero-ref path; callers must respect the implied publication/lifetime rules.
- Shared trace path buffer is global and serialized by spinlock, so trace paths are safe but not reentrant without that contract.

Study notes:
- This header is the best map of internal cgroup architecture in this subset: mount context, membership graph, migration state, and file-operation context all appear here.
- The v1-specific declarations at the end clearly separate legacy hierarchy entry points from generic cgroup core.
