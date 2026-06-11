# Research: sources/bpf-next/samples/bpf/cpustat_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/cpustat_kern.c`
Tracepoint BPF program pair for `power/cpu_idle` and `power/cpu_frequency`, tracking per-CPU cstate and pstate durations in array maps. Important symbols are the fixed platform assumptions (`MAX_CPU=8`, `cpu_opps[]`, `MAX_*_ENTRIES`), the state/timestamp layout in `my_map`, and the duration maps `cstate_duration` and `pstate_duration`. It depends on power tracepoint formats and BPF helpers like `bpf_map_lookup_elem` and `bpf_ktime_get_ns`; integration role is the kernel-side collector for the matching userspace reporter. Main risk is hard-coded topology/frequency knowledge: it is tailored to a specific HiKey-like platform, so portability and correctness degrade quickly elsewhere.
