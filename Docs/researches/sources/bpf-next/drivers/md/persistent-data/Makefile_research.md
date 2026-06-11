# Research: sources/bpf-next/drivers/md/persistent-data/Makefile

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/Makefile`
- Purpose: object composition for the `dm-persistent-data` module/library.
- Important symbols/configuration: `dm-persistent-data-objs` aggregates array, bitset, block manager, space map, transaction manager, and btree implementation files.
- Dependencies: build output depends entirely on `CONFIG_DM_PERSISTENT_DATA`.
- Integration role: shows the internal layering: low-level block manager and space maps under transaction manager, then btree/array/bitset abstractions on top.
- Risks: file order is not semantic, but the list is a useful inventory of the subsystem surface visible in this prompt.
- Study notes: missing from this subset are `dm-space-map.h` consumers and any superblock-format code; this library is meant to be embedded by other DM targets.
