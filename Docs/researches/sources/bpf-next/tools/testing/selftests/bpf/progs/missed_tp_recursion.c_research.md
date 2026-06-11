# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/missed_tp_recursion.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/missed_tp_recursion.c`
Purpose: recursion test through tracepoints instead of kfuncs. A kprobe on `bpf_fentry_test1` calls `bpf_printk()`, and three tracepoint programs are attached to `bpf_trace_printk`. Risk focus is suppressing or handling tracepoint recursion caused by helpers.
