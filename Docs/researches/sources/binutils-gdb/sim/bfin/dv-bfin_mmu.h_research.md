# Research: sources/binutils-gdb/sim/bfin/dv-bfin_mmu.h

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_mmu.h`
Public MMU API plus a large set of Blackfin MMU/CPLB/DTEST bit definitions. It also explicitly `#undef PAGE_SIZE` to avoid host-header collisions, which matters because the file then redefines `PAGE_SIZE` as a CPLB field mask. This header is central to exception/memory code because it exports both helpers and register bit semantics.
