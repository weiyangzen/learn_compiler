# Research: sources/bcc/libbpf-tools/tcprtt.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcprtt.h`
Shared histogram key/value schema for RTT aggregation. `struct hist` contains optional sum/count extension fields plus `slots[MAX_SLOTS]`, and `struct hist_key` contains address family plus a fixed 16-byte address key. This is the whole on-wire/on-map ABI for `tcprtt`.
