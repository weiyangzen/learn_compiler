# Research: sources/bpf-next/arch/x86/include/asm/cpuid/types.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpuid/types.h`
- Purpose: type definitions for CPUID register groups and descriptor parsing.
- Important symbols: `struct cpuid_regs`, `enum cpuid_regs_idx`, leaf constants `CPUID_LEAF_*`, `union leaf_0x2_regs`, cache/TLB descriptor enums, `struct leaf_0x2_table`, `cpuid_0x2_table`, `TLB_0x63_2M_4M_ENTRIES`.
- Dependencies/integration: used by `cpuid/api.h` and cache/TLB discovery code.
- Risks/study notes: packed 1-byte enums and shared union fields mean layout stability matters; the cache vs TLB type-space separation is explicitly enforced.
