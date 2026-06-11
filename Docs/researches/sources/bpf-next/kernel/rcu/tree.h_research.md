# Research: sources/bpf-next/kernel/rcu/tree.h

Source group: `group-003929-58d12a76f8e6`
Grouped report: `Docs/researches/groups/group-003929-58d12a76f8e6_research.md`

## `sources/bpf-next/kernel/rcu/tree.h`
- Purpose: internal Tree RCU type and constant definitions shared across `tree.c` and the included helper headers.
- Important symbols:
  - `struct rcu_node`: hierarchical aggregation node tracking GP/exeditited masks, blocked preempted tasks, boosting, nocb waitqueues, expedited worker state, and tree topology (`parent`, `grplo/grphi`, `grpmask`, `level`).
  - `struct rcu_data`: per-CPU state for normal/expedited QS tracking, segmented callback list (`cblist`), dynticks snapshots, nocb offload state, per-CPU RCU kthread state, barrier bookkeeping, and stall diagnostics.
  - `struct rcu_state`: global state containing the dense `rcu_node` array, GP sequence/state, barrier serialization, expedited GP serialization, synchronize_rcu waiter-list state, and nocb-global state.
  - `union rcu_noqs`, `struct rcu_snap_record`, `struct sr_wait_node`, `struct rcu_exp_work`.
- Configuration and layout details:
  - GP state flags: `RCU_GP_FLAG_INIT/FQS/OVLD`; GP lifecycle states: `RCU_GP_IDLE` through `RCU_GP_CLEANED`.
  - Callback/QS timing constants: `RCU_JIFFIES_TILL_FORCE_QS`, `RCU_JIFFIES_FQS_DIV`, `RCU_STALL_RAT_DELAY`.
  - Synchronize_rcu waiter-list limits: `SR_MAX_USERS_WAKE_FROM_GP`, `SR_NORMAL_GP_WAIT_HEAD_MAX`.
  - Flavor naming comes from `CONFIG_PREEMPT_RCU` via `RCU_ABBR` and `RCU_NAME[_RAW]`.
- Dependencies: imports kernel locking/threading primitives, `rcu_node_tree.h` geometry macros, and `rcu_segcblist.h`. Also declares many forward hooks implemented in `tree_plugin.h`, `tree_stall.h`, and nocb/boost code.
- Integration role: this header defines the ABI between the core GP engine and its subcomponents. Many functions in `tree.c` assume exact field ownership and lock rules documented by member comments here.
- Risks:
  - Field semantics are highly lock-dependent; several members are only safe under the root `rcu_node` lock, leaf lock, nocb lock, or hotplug lock.
  - Cacheline placement annotations show performance sensitivity; moving fields carelessly can change contention behavior.
  - `rcu_data` mixes normal, expedited, nocb, boosting, and diagnostics state, so it is easy to miss config-conditional invariants.
- Study notes:
  - Read member comments closely; they effectively document the concurrency contract.
  - Build a map of which fields belong to normal GP, expedited GP, nocb offload, and barrier paths before diving back into implementation.
