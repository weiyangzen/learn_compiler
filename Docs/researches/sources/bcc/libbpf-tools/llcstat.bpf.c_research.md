# Research: sources/bcc/libbpf-tools/llcstat.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/llcstat.bpf.c`
Perf-event BPF program for attributing last-level cache references and misses. `trace_event()` builds a key of CPU, PID, and either PID or TID depending on `targ_per_thread`, then accumulates sampled miss/ref counts in the `infos` hash and refreshes `comm`. Two `SEC("perf_event")` entry points distinguish miss vs reference sources but share the same accounting path. Dependencies are the shared key/value structs in `llcstat.h` and whatever user-space perf events attach these programs. Risks/study notes: counts are sample-period weighted rather than exact event totals; there is no filtering beyond per-thread aggregation mode; aggregation is per CPU as well as per task identity.
