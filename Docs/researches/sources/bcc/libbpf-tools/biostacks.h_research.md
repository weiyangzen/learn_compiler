# Research: sources/bcc/libbpf-tools/biostacks.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biostacks.h`
- Purpose/role: shared key/value layout for stack-attributed block-latency histograms.
- Key points: `struct rqinfo` includes PID, kernel stack size, fixed stack array, comm, and device; `struct hist` is a `MAX_SLOTS` log2 histogram. Study note: because `rqinfo` is the map key, any change to stack depth or ordering changes aggregation identity.
