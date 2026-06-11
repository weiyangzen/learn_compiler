# Research: sources/bpf-next/arch/x86/include/asm/posted_intr.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/posted_intr.h`
Defines posted-interrupt descriptor layout (`struct pi_desc`) plus helpers for harvesting PIR bits, toggling ON/SN control bits, and probing pending posted MSIs. Depends on atomic bitops, `arch_xchg`, bitmap helpers, APIC vector definitions, and optional `CONFIG_X86_POSTED_MSI`. Integration role: low-level VT-d/KVM posted-interrupt control path optimized around cacheline contention with the IOMMU. Risk: the PIR harvesting order is intentionally tuned for cache-state behavior; refactoring it naively could regress interrupt latency.
