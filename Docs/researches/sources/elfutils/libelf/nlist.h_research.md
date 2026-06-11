# Research: sources/elfutils/libelf/nlist.h

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/nlist.h`
Public compatibility header declaring `struct nlist` and `nlist()`. The struct only carries name, value, section number, type, storage class, and auxiliary count, matching historical expectations rather than full ELF symbol richness. Integration-wise it is a thin legacy-facing surface over `nlist.c`.
