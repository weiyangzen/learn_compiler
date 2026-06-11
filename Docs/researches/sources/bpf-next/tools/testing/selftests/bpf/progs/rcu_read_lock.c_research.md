# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rcu_read_lock.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rcu_read_lock.c`
Purpose: extensive verifier/resource-state coverage for `bpf_rcu_read_lock()/unlock()` in sleepable and non-sleepable programs. It includes positive task/cgroup/task-storage access patterns, explicit acquire/release escape via `bpf_task_acquire`, and many imbalance or forbidden-sleepable-helper cases, plus subprogram/global-function propagation tests. Dependencies are task storage, key/task ksyms, `bpf_copy_from_user*`, and CO-RE task traversal; risk is this file is almost entirely about verifier state modeling across control flow and call graph boundaries.
