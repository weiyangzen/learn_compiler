# Research: sources/bpf-next/samples/bpf/offwaketime.bpf.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/offwaketime.bpf.c`
Profiles off-CPU blocked time by correlating a waker stack with a target stack: `waker` stores wakeup metadata, `oncpu` measures time until the task next runs, and `update_counts` aggregates microsecond deltas keyed by `{waker,target,wret,tret}` plus stack IDs. It depends on tracepoint/kprobe contexts, `stackmap`, `BPF_CORE_READ`, and several hash maps (`counts`, `start`, `wokeby`). Integration role is the kernel-side collector for folded stack-style offwaketime reporting. Risks are map pressure/collisions, task lifecycle races, and dependence on tracepoint payload/stack capture support.
