# Research: sources/bcc/libbpf-tools/biolatency.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biolatency.h`
- Purpose/role: shared histogram key/value definitions for block-latency aggregation.
- Key points: `struct hist_key` holds `cmd_flags` and device ID; `struct hist` is a fixed `MAX_SLOTS` log2 histogram; `MKDEV` encodes `(major,minor)`. Study note: device encoding is reused across multiple block tools, so consumers must treat `dev` as packed major/minor, not raw kernel `dev_t`.
