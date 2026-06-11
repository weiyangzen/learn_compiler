# Research: sources/bpf-next/kernel/rcu/rcu_segcblist.h

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/rcu_segcblist.h`
Purpose: internal header exposing segmented callback list APIs plus small inline predicates/accessors.

Important symbols/configuration: `rcu_cblist_n_cbs()`, `rcu_segcblist_n_cbs()`, `rcu_segcblist_empty()`, `rcu_segcblist_is_enabled()`, `rcu_segcblist_is_offloaded()`, `rcu_segcblist_restempty()`, `rcu_segcblist_segempty()`, and the full function prototypes for list manipulation.

Dependencies: includes public `linux/rcu_segcblist.h`, so this file layers internal helpers on top of the shared type definitions and flags.

Integration role: gives the rest of RCU a lightweight way to query list state without open-coding pointer/flag logic, while hiding implementation in `rcu_segcblist.c`.

Risks: comments explicitly warn that `head == NULL` does not always mean “no callbacks exist” because invocation can temporarily detach groups; callers should often prefer `rcu_segcblist_n_cbs()`. Offloaded-state checks are config-sensitive.

Study notes: this header is mostly about invariants. The segment-emptiness helpers define how tail pointers encode segment boundaries, which is necessary to follow the `.c` algorithms.
