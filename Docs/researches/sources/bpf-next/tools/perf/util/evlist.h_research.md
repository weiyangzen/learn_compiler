# Research: sources/bpf-next/tools/perf/util/evlist.h

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/evlist.h`
Public API and state for `struct evlist`: wraps `struct perf_evlist` with perf-tool-specific state such as enable flags, ID positions, backward-mmap state machine, workload/process-control fds, stats, selected event, event-enable timer, metric-event tree, and deferred samples; it also defines the iterator macros, control-command strings, and many lifecycle/configuration entry points.  
Study notes/risk: the header is effectively the contract for most perf record/stat/report event-list operations, and the documented `bkw_mmap_state` transitions plus the CPU-iterator semantics are especially important because later code assumes callers preserve those invariants.
