# Research: sources/bcc/libbpf-tools/bitesize.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bitesize.h`
- Purpose/role: shared histogram-key ABI for request-size distribution.
- Key points: `struct hist_key` is only a fixed-size `comm`; `struct hist` is a `MAX_SLOTS` array; device macros are present for BPF-side filtering. Study note: since the key omits PID/device, userspace section titles (“Process Name”) are really comm-based aggregations.
