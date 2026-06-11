# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_host.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_host.h`
Main PowerPC KVM host architecture header, defining most persistent VM/VCPU/IRQ/MMU state. Important content includes `struct kvm_arch`, `struct kvm_vcpu_arch`, stats structs, memslot/rmap/HPTE structures, VPA/MMU abstractions, nested-v2 IO config, interrupt controller integration, MMIO caching, timing accumulators, and many PowerPC-specific state flags and constants. Dependencies are broad: generic KVM types, processor/page/cache/HV/MMU headers, and many config gates for Book3S HV/PR, XICS/XIVE, MPIC, TM, etc.; integration role is the architectural contract between generic KVM core and PPC implementations. Risk/study note: this header is layout-critical and highly config-fragmented, so field presence, endian handling in shared regs, and real-mode interactions must be audited before any structural change.
