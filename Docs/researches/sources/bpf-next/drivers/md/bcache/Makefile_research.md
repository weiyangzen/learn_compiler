# Research: sources/bpf-next/drivers/md/bcache/Makefile

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/Makefile`
- Defines the bcache compilation unit list and order for the `bcache.o` aggregate.
- Important build wiring: core subsystems here include allocation (`alloc.o`), btree/key management (`bset.o`, `btree.o`), metadata/journal (`journal.o`, `super.o`), I/O (`io.o`, `request.o`, `writeback.o`), and sysfs/trace/debug modules.
- Study notes: the split reflects the architectural comments in `bcache.h`: bucket allocator, btree/index, journal, writeback, and moving GC are distinct subsystems.
