# Research: sources/bcc/libbpf-tools/ksnoop.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/ksnoop.h`
Core ABI/config header for the generic tracer. It defines argument numbering, flags for pointers/members/predicates/stash state, fixed maxima for function traces and trace buffer sizes, and the shared `struct value`, `struct func`, `struct trace_data`, and `struct trace` layouts that are written by user space and consumed/mutated by BPF. Integration-wise this is the most important contract in ksnoop: map value size, perf payload format, and semantic flags all live here. Study note: `struct trace` mixes read-mostly template fields with mutable runtime state, which is why the BPF side must clear selective fields carefully.
