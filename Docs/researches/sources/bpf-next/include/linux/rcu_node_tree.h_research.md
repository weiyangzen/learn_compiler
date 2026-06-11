# Research: sources/bpf-next/include/linux/rcu_node_tree.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rcu_node_tree.h`
Compile-time derivation of TREE_RCU/TREE_SRCU hierarchy shape from `NR_CPUS` and `CONFIG_RCU_FANOUT*`. Important outputs are `RCU_NUM_LVLS`, per-level node-count macros, and initialization/name arrays; risk is configuration-sensitive scaling and memory-layout consequences, with an explicit compile-time failure if fanout is insufficient.
