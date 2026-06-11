# Research: sources/bpf-next/samples/bpf/spintest.bpf.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/spintest.bpf.c`
Stress-style tracing object that attaches kprobes to many spinlock-related symbols and some internal BPF map helpers, then exercises map update/delete and stack-id collection in each hit. The `PROG` macro defines identical handlers, and maps include a normal hash, percpu hash, and stack trace map. Integration role is to probe whether BPF map/spinlock paths behave correctly under heavy internal locking activity. Risks are probe volume, recursion sensitivity, and dependence on wildcard kprobe symbol availability.
