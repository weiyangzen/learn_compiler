# Research: sources/bpf-next/mm/memcontrol-v1.c

Source group: `group-004005-2100a33726e2`
Grouped report: `Docs/researches/groups/group-004005-2100a33726e2_research.md`

## `sources/bpf-next/mm/memcontrol-v1.c`

Purpose: cgroup v1 memory controller implementation details that are no longer part of the unified v2 model, especially soft-limit reclaim, legacy threshold/eventfd notifications, legacy memory+swap accounting glue, v1 OOM handling, and cgroup file operations for `memory.*`, `memsw.*`, and deprecated `kmem.*`/event interfaces.

Important symbols/configuration: soft-limit infrastructure centers on `soft_limit_tree`, `struct mem_cgroup_tree_per_node`, `memcg1_update_tree()`, `memcg1_soft_limit_reclaim()`, and `mem_cgroup_soft_reclaim()`. Event/threshold machinery centers on `struct mem_cgroup_event`, `__mem_cgroup_threshold()`, `__mem_cgroup_usage_register_event()`, and `memcg_write_event_control()`. OOM flow centers on `mem_cgroup_oom_trylock()`, `mem_cgroup_oom_synchronize()`, `memcg1_oom_prepare()`, and `memcg1_oom_finish()`. Legacy file ABI is declared in `mem_cgroup_legacy_files[]` and `memsw_files[]`. Key config guards are `CONFIG_MEMCG_V1`, `CONFIG_MMU`, `CONFIG_NUMA`, `CONFIG_PREEMPT_RT`, `CONFIG_SWAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SLUB_DEBUG`.

Dependencies: tied directly to `struct mem_cgroup`, page counters, LRUvec stats, reclaim (`try_to_free_mem_cgroup_pages()`, `mem_cgroup_shrink_node()`), swap accounting (`swap_cgroup_record()`, `mem_cgroup_uncharge_swap()`), cgroup core/kernfs/eventfd/poll/workqueue, and optional multi-gen LRU (`lru_gen_enabled()` / `lru_gen_soft_reclaim()`). It also assumes many helpers/types from `memcontrol.h`, `internal.h`, and `swap.h`.

Integration role: provides the legacy ABI surface and runtime behavior for cgroup v1 memory control. Charge/uncharge paths call `memcg1_commit_charge()`, `memcg1_uncharge_batch()`, `memcg1_swapout()`, and `memcg1_swapin()` to update statistics and trigger threshold/soft-limit side effects. Userspace-facing files dispatch into resize/reset/stats/swappiness/OOM/event handlers. Init/offline hooks (`memcg1_memcg_init()`, `memcg1_css_offline()`, `memcg1_init()`) wire per-cgroup and per-node legacy state into the broader memcg subsystem.

Risks: much of this code is explicitly deprecated but still user-visible, so compatibility matters more than elegance. Several paths are disabled or rejected on `CONFIG_PREEMPT_RT`. Soft-limit reclaim is best-effort and racy by design; RB-tree state is per-node and manually synchronized. Threshold arrays use RCU plus spare-buffer swapping, which is subtle but necessary for lockless readers. OOM handling combines subtree locking, waitqueues, and async userspace recovery semantics; mistakes here risk deadlocks or missed wakeups. The `cgroup.event_control` path is called out in comments as over-engineered and unsuitable for new use.

Study notes: the file falls into four clusters: reclaim/soft limits, event notifications, OOM policy, and file ABI handlers. For understanding behavior, start at `mem_cgroup_legacy_files[]` to see exposed knobs, then trace each knob to its handler, especially `limit_in_bytes`, `soft_limit_in_bytes`, `oom_control`, and `cgroup.event_control`. The charge path hooks are smaller than the control-plane code but are what keep the soft-limit tree and threshold notifications alive.
