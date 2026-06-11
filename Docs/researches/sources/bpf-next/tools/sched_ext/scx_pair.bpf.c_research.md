# Research: sources/bpf-next/tools/sched_ext/scx_pair.bpf.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_pair.bpf.c`
Implements a pairwise core-scheduling demo: each CPU is paired with another CPU, and both siblings must run tasks from the same cgroup at a time. Major data structures are `pair_ctx` (shared per pair with locking, active/preempted masks, current cgroup and draining state), `top_q` of candidate cgroups, per-cgroup FIFO queues via an array-of-maps plus a cgroup→queue-index hash, and stats/UEI state. Integration relies on CPU acquire/release callbacks to handle higher-priority preemption correctly, cgroup lifecycle callbacks to allocate queue IDs, and a lot of opportunistic lock-dropping due to BPF synchronization limits. Risks/study notes: the implementation is intentionally awkward because BPF lacks better dynamic containers; queue-index allocation is a manual IDR-like scheme, and correctness depends on careful but non-atomic coordination across multiple maps.
