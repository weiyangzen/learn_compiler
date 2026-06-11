# Research: sources/bpf-next/arch/arc/include/asm/pgtable-bits-arcv2.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/pgtable-bits-arcv2.h`
Defines ARC PTE flag bits, default user/kernel protections, PTE mutators/accessors, swap-entry encoding, and MMU-cache update hooks. Integration role is the software page-table format used by TLB management and generic MM. Risks: software-managed `_PAGE_ACCESSED/_PAGE_DIRTY`, swap encoding sharing `_PAGE_DIRTY` as exclusive marker, and the special COW rule that writable private mappings start without write permission.
