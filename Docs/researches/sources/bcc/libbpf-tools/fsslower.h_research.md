# Research: sources/bcc/libbpf-tools/fsslower.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsslower.h`
- Purpose/role: event ABI for slow filesystem operation records.
- Key points: `struct event` contains latency in us, end timestamp, file offset, size, PID, operation enum, basename, and task name; `FILE_NAME_LEN` is only 32 bytes. Study note: filename truncation is likely on long basenames, and CSV/human printers both rely on this exact packed layout.
