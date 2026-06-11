# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_32.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_32.h`
Small Book3S-32 specialization header. It exposes trivial `svcpu_get/put`, page-table/segment constants (`PTE_SIZE`, `SR_INVALID`, `PTE_*`, `SID_SHIFT`, `ESID_MASK`, `VSID_MASK`, `VPN_SHIFT`), and is primarily consumed by 32-bit KVM MMU code. Integration role is to keep shadow-vCPU and classic PPC hash-MMU encodings centralized. Risk/study note: constants here are low-level translation encodings, so any mismatch with actual 32-bit hash MMU code corrupts address translation.
