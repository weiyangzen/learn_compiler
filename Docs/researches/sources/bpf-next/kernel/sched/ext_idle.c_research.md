# Research: sources/bpf-next/kernel/sched/ext_idle.c

Source group: `group-003933-1be54b3e3075`
Grouped report: `Docs/researches/groups/group-003933-1be54b3e3075_research.md`

## `sources/bpf-next/kernel/sched/ext_idle.c`
- Purpose: implements built-in idle-CPU tracking and the default SCX CPU-selection policy, plus the BPF kfunc API exposing those facilities to sched_ext programs.
- Important symbols/configuration:
  - Static keys: `scx_builtin_idle_enabled`, `scx_builtin_idle_per_node`, `scx_selcpu_topo_llc`, `scx_selcpu_topo_numa` gate fast paths at runtime.
  - Idle state storage: `struct scx_idle_cpus`, `scx_idle_global_masks`, `scx_idle_node_masks`, and per-CPU temporary masks `local_*_idle_cpumask`.
  - Topology helpers: `llc_weight()/llc_span()`, `numa_weight()/numa_span()`, `llc_numa_mismatch()`, `scx_idle_update_selcpu_topology()`.
  - Selection path: `scx_select_cpu_dfl()` is the core policy engine; it prioritizes full-idle SMT cores, previous CPU reuse, SMT sibling reuse, LLC locality, NUMA locality, then any idle CPU.
  - Idle mask maintenance: `scx_idle_init_masks()`, `update_builtin_idle()`, `__scx_update_idle()`, `scx_idle_enable()`, `scx_idle_disable()`.
  - BPF ABI surface: `scx_bpf_select_cpu_dfl()`, `__scx_bpf_select_cpu_and()`, `scx_bpf_pick_idle_cpu[_node]()`, `scx_bpf_pick_any_cpu[_node]()`, idle-cpumask getters, and BTF registration via `scx_kfunc_set_idle` / `scx_kfunc_set_select_cpu`.
- Dependencies/integration:
  - Includes `ext_idle.h`, and uses scheduler topology (`sd_llc`, `sd_numa`, `sched_domain`, `sched_group`), cpumask/nodemask helpers, rq locking, RCU, static branches, and SCX internals like `scx_root`, `SCX_CALL_OP`, `ops_cpu_valid()`, `scx_prog_sched()`, `scx_locked_rq()`.
  - Bridges core idle transitions to BPF-visible helpers; if `ops.update_idle()` is present without `SCX_OPS_KEEP_BUILTIN_IDLE`, many helpers become intentionally unavailable.
- Risks:
  - Idle masks are deliberately racy in places for performance; correctness relies on self-correction and test-and-clear claiming.
  - `pick_idle_cpu_from_online_nodes()` is explicitly `O(N^2)` in NUMA node count.
  - `BUG_ON()` allocation failures make init fatal rather than recoverable.
  - Locking rules are subtle: `select_cpu_from_kfunc()` conditionally depends on `pi_lock`, rq lock ownership, and RCU context; cross-task misuse is rejected.
  - Compatibility note: `scx_bpf_select_cpu_and()` is marked for removal in `v6.22`.
- Study notes:
  - The long comment above `scx_select_cpu_dfl()` is the best high-level description of current policy.
  - The kfunc registration blocks at the end are the binary/tooling-relevant export list for BPF consumers.
  - The file mixes policy, state tracking, and BPF ABI plumbing; reading in that order helps.
