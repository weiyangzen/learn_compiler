# Research: sources/bpf-next/tools/perf/util/evlist.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/evlist.c`
Large control plane for event lists: creation/init/destruction, event insertion and grouping, ID-position derivation, CPU/thread map creation, mmap setup, workload fork/cork logic, enable/disable paths, sample parsing, pollfd/control-fd management, delayed enable timers, name uniquification, branch-counter bookkeeping, and assorted validation helpers.  
Integration/risk: this is one of perf’s main orchestration modules and touches PMUs, mmap transport, BPF filters, tracing, threading, and workload launch, so the main study areas are iterator semantics (`evlist_cpu_iterator` with optional affinity), control protocol parsing (`enable/disable/snapshot/evlist/stop/ping`), and edge behavior around grouped events, dummy events, and backward ring-buffer state transitions.
