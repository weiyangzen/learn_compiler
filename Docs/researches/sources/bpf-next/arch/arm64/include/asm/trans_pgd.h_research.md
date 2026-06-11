# Research: sources/bpf-next/arch/arm64/include/asm/trans_pgd.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/trans_pgd.h`
Purpose: interface for constructing transitional page tables/identity maps. `trans_pgd_info` supplies a caller-owned single-page zeroed allocator, and the APIs create copied PGDs, idmap a page, or copy EL2 vectors. Risk: the allocator contract is strict; failures return `-ENOMEM`, and outputs like `trans_ttbr0`/`t0sz` are low-level boot/runtime mapping inputs.
