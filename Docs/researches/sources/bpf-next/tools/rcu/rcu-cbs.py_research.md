# Research: sources/bpf-next/tools/rcu/rcu-cbs.py

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/rcu/rcu-cbs.py`
A `drgn` debugging script that totals outstanding RCU callbacks across CPUs by locating the per-CPU `rcu_*_data` array and summing `rdp.cblist.len`. `get_rdp0()` handles kernel-version variation by probing `rcu_preempt_data`, then `rcu_sched_data`, then `rcu_data`, all from `kernel/rcu/tree.c`. Dependencies are `drgn`, `drgn.helpers.linux`, kernel debuginfo/BTF, and access to live kernel memory. Risk: it assumes the chosen RCU flavor is representative and that the `cblist.len` field exists with compatible semantics.
