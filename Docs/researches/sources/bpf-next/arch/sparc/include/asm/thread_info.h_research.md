# Research: sources/bpf-next/arch/sparc/include/asm/thread_info.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/thread_info.h`
Purpose: wrapper selecting 32-bit or 64-bit low-level thread-info layout. Integration is universal across traps, scheduler, syscalls, and uaccess. The real ABI is in the variant headers.
