# Research: sources/bpf-next/tools/sched_ext/scx_qmap.c

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/scx_qmap.c`
Userspace front-end for `scx_qmap`, exposing many CLI toggles that map almost directly into BPF rodata or struct_ops flags. It sets slice duration, error/stall injection, infinite-dispatch looping, batch size, trace/debug toggles, sub-scheduler cgroup inode ID, disallowed TGID, exit-dump size, partial switching, ALWAYS_ENQ_IMMED, and immed-stress frequency, then loads/attaches and prints live stats and CPU perf summaries. Integration is close to the BPF scheduler’s test surface: this binary is essentially a runtime parameterizer for many independent feature paths. Study note: because several flags intentionally trigger errors, stalls, or verifier-stressing behavior, safe use requires understanding which options are diagnostic rather than operational.
