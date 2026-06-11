# Research: sources/bpf-next/security/landlock/errata/abi-6.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/errata/abi-6.h`
Purpose: documents and registers erratum 2 for ABI 6. Important symbols: `LANDLOCK_ERRATUM(2)`. Dependencies: `errata.h`. Integration role: surfaces the same-process signal-scoping relaxation for multithreaded userspace. Risks/study notes: useful when reading `task.c`, where same-thread-group exceptions now align with the documented fix.
