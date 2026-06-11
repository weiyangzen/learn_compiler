# Research: sources/bpf-next/kernel/rcu/rcu.h

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/rcu.h`
Purpose: shared internal RCU definitions spanning grace-period sequence arithmetic, debug helpers, stall/tracing hooks, topology helpers, and compile-time wrappers across RCU variants.

Important symbols/configuration: sequence helpers `rcu_seq_start()`, `rcu_seq_end()`, `rcu_seq_snap()`, `rcu_seq_done()`, `rcu_seq_diff()`, plus `RCU_GET_STATE_COMPLETED` and `RCU_SEQ_GP`. Debug/object helpers `debug_rcu_head_queue()` and `debug_rcu_head_unqueue()`. Tree-RCU geometry helpers, `raw_spin_*_rcu_node()` wrappers, and many config-specific stubs/prototypes.

Dependencies: tracepoints, slab/debug object support, many config gates (`CONFIG_TINY_RCU`, `CONFIG_RCU_STALL_COMMON`, `CONFIG_TASKS_RCU*`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_TREE_RCU`, `CONFIG_TINY_SRCU`), and external globals/functions from the rest of the RCU subsystem.

Integration role: acts as the internal glue header that normalizes behavior across tree/tiny/tasks/srcu implementations and provides ordering-safe lock wrappers for `rcu_node` tree traversal.

Risks: sequence-counter helpers encode subtle state bits and ordering requirements; misuse can break grace-period detection. The custom `raw_spin_*_rcu_node()` wrappers exist specifically because ordinary unlock-then-lock across different nodes loses transitivity; bypassing them would introduce weak-memory bugs.

Study notes: this is mostly infrastructure and conditional API shaping, not a standalone algorithm. Focus first on the `rcu_seq_*` helpers and the `rcu_node` lock wrappers; they explain many ordering assumptions elsewhere.
