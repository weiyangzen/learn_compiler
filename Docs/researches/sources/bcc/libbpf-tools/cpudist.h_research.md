# Research: sources/bcc/libbpf-tools/cpudist.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cpudist.h`
- Purpose/role: shared histogram layout for CPU time distributions.
- Key points: `struct hist` combines `slots[MAX_SLOTS]` with a stored `comm` string used only when per-process/thread modes are enabled. Study note: the `comm` is initialized when a histogram key is first created, so later exec/rename changes are not retroactively reflected.
