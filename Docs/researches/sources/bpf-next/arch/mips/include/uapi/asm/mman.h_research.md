# Research: sources/bpf-next/arch/mips/include/uapi/asm/mman.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/mman.h`
- MIPS UAPI memory-management flags for `mmap`, `mprotect`, `msync`, `mlock*`, and `madvise`.
- Important details: MIPS-specific flag numeric assignments (`MAP_FIXED`, `MAP_AUTOGROW`, etc.), modern Linux flags (`MAP_FIXED_NOREPLACE`, `MADV_POPULATE_*`, `MADV_COLLAPSE`), and protection-key masks.
- Study note: these numeric values define the userspace syscall ABI.
