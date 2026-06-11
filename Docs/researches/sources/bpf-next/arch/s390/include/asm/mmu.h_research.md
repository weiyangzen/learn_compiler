# Research: sources/bpf-next/arch/s390/include/asm/mmu.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/mmu.h`
Defines `mm_context_t` for s390: attach mask, flush accounting, gmap list/ASCEs, vDSO base, protected guest count, and `allow_cow_sharing`. This is the per-`mm_struct` architecture state that underpins ASCE switching, KVM/gmap sharing, and secure-guest policy. Risk/study focus: `protected_count` and `allow_cow_sharing` materially affect page-table and zeropage behavior elsewhere.
