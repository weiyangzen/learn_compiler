# Research: sources/bpf-next/include/linux/rcu_segcblist.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rcu_segcblist.h`
Definition header for simple and segmented RCU callback lists, including detailed NOCB offload/de-offload state-machine commentary. Important pieces are `struct rcu_cblist`, `struct rcu_segcblist`, segment index semantics (`RCU_DONE_TAIL` etc.), per-segment GP tracking, and flags like `SEGCBLIST_OFFLOADED`; risk is very high semantic complexity because correctness depends on exact tail/length/grace-period invariants.
