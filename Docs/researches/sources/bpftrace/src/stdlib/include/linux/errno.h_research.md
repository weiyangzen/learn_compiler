# Research: sources/bpftrace/src/stdlib/include/linux/errno.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/errno.h`
- Purpose: thin UAPI forwarding header for errno values.
- Important symbols: none defined directly; it delegates to `asm/errno.h`.
- Dependencies: architecture-specific `asm/errno.h`.
- Integration role: keeps users of Linux UAPI on a stable include path while deferring actual numeric errno definitions to the arch layer.
- Risks/study notes: all semantics come from the included asm header, which is not shown here.
