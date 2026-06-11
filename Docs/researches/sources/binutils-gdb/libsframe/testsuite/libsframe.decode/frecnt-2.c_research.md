# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-2.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-2.c`
- Similar to `frecnt-1.c`, but fixture `DATA2` is expected to contain two FDEs with four FREs each.
- Important loop checks that every decoded FDE reports the same FRE count.
- Integration role: validates multi-FDE traversal and descriptor indexing.
- Dependencies: same harness, decoder APIs, standard file I/O.
- Risks/study notes: does not inspect ordering or address data, only counts.
