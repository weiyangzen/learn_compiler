# Research: sources/bpf-next/include/linux/rcu_sync.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rcu_sync.h`
Lightweight RCU-based synchronization helper for readers with a fastpath and updaters that occasionally force grace-period coordination. Important symbols are `struct rcu_sync`, `rcu_sync_is_idle()`, and the init/enter/exit/dtor APIs; the primary risk is using the idle check outside an RCU read-side critical section, which the header explicitly treats as suspicious.
