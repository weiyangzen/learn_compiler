# Research: sources/bpf-next/include/linux/align.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/align.h`
- Purpose: thin wrapper re-exporting VDSO alignment helpers into the normal kernel include namespace.
- Important symbols/configuration: just includes `<vdso/align.h>`.
- Dependencies/integration: acts as an include indirection point.
- Risks: none visible here.
- Study notes: any meaningful alignment macros are defined in the included header, not this file.
