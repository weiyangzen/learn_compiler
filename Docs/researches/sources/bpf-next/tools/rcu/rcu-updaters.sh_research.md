# Research: sources/bpf-next/tools/rcu/rcu-updaters.sh

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/rcu/rcu-updaters.sh`
Wraps `bpftrace` to histogram which kernel entry points initiate RCU grace periods or related synchronization operations. The probe list spans classic RCU, tasks RCU, SRCU, barriers, and polling APIs, with an optional timed exit via `interval:s:<duration> { exit(); }`. Integration depends on `bpftrace` and kernel kprobe visibility; missing functions are expected and documented as non-fatal. Risk: the probe set is hard-coded, so symbol renames or configuration-dependent omissions reduce fidelity.
