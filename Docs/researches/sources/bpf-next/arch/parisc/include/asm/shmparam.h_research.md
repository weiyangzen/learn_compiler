# Research: sources/bpf-next/arch/parisc/include/asm/shmparam.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/shmparam.h`
Shared-memory alignment and coloring policy for PA’s VIPT caches: `SHMLBA` equals `PAGE_SIZE`, and `SHM_COLOUR` is 4MB. This is user-visible mmap/shm behavior and exists to prevent harmful aliasing.
