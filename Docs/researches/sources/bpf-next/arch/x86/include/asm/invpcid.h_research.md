# Research: sources/bpf-next/arch/x86/include/asm/invpcid.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/invpcid.h`
Wraps the `invpcid` instruction and exposes type-specific helpers for per-address, per-PCID, and global/non-global TLB invalidation. This is critical MMU/TLB control code; the memory clobber is intentional and important, and callers must pick the correct invalidation scope.
