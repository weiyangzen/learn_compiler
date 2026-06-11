# Research: sources/bpf-next/arch/arm/lib/strchr.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/strchr.S`
Byte-by-byte `strchr` assembly implementation. It masks the search char to 8 bits, scans until match or NUL, and returns the matching pointer or `NULL`.
