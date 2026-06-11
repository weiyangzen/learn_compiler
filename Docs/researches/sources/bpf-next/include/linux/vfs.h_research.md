# Research: sources/bpf-next/include/linux/vfs.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vfs.h`
Purpose: compatibility include wrapper exposing `statfs`-related VFS definitions. Important symbols: only the include of `<linux/statfs.h>`. Dependencies: statfs header. Integration role: stable include path for older/newer code expecting `linux/vfs.h`. Risks: this file provides almost nothing itself. Study notes: treat as a legacy shim.
