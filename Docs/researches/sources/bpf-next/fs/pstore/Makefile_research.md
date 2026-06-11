# Research: sources/bpf-next/fs/pstore/Makefile

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/Makefile`
- Purpose: maps Kconfig selections to the pstore object graph.
- Important symbols: `pstore.o` aggregates `inode.o` and `platform.o`, optionally `ftrace.o` and `pmsg.o`; standalone modules/objects are `ramoops.o`, `pstore_zone.o`, and `pstore_blk.o`.
- Dependencies/config: driven by `CONFIG_PSTORE*` symbols from `Kconfig`.
- Integration role: shows the architectural split: core filesystem + platform registry, optional frontends, RAM backend, zone abstraction, and block backend.
- Risks: object composition matters for symbol availability; e.g. `internal.h` inlines differ based on whether feature objects are linked.
- Study notes: use this as the high-level map of pstore layering before diving into code.
