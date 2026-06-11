# Research: sources/bcc/libbpf-tools/bits.bpf.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bits.bpf.h`
- Purpose/role: small BPF-side utility header for one-time reads/writes and log2 bucket calculations.
- Key points: `READ_ONCE`/`WRITE_ONCE` macros and `log2`/`log2l` are reused across multiple histogram tools. Study note: the bucket math here defines the histogram shape for latency/size/frequency tools, so any change affects cross-tool comparability.
