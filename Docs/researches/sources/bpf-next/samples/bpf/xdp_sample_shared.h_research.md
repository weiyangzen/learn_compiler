# Research: sources/bpf-next/samples/bpf/xdp_sample_shared.h

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_sample_shared.h`
- Purpose: cross-boundary stats record definition shared by BPF and userspace XDP sample components.
- Key pieces: `struct datarec` tracks `processed`, `dropped`, `issue`, and either `xdp_pass`/`info`, plus `xdp_drop` and `xdp_redirect`; it is aligned to 64 bytes to reduce false sharing and suit mmap/per-CPU aggregation.
- Integration/risk/study notes: used throughout `xdp_sample.bpf.*` and `xdp_sample_user.*`; field overloading through the union is compact but context-sensitive, so readers must know which map semantics they are interpreting.
