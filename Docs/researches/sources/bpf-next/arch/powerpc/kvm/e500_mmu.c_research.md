# Research: sources/bpf-next/arch/powerpc/kvm/e500_mmu.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu.c`
- Purpose: guest-visible e500 TLB emulation, lookup, invalidation, miss delivery, translation, userspace-configurable SW TLB geometry, and guest TLB buffer allocation/ownership.
- Important symbols/config: `kvmppc_e500_tlb_index()` searches guest TLBs; `kvmppc_e500_deliver_tlb_miss()` synthesizes MAS0/1/2/6 for miss handlers; `kvmppc_e500_emul_tlbwe/tlbre/tlbsx/tlbivax/tlbilx` implement BookE MMU ops; `kvm_vcpu_ioctl_config_tlb()` lets userspace provide a shared TLB backing array. `KVM_CAP_SW_TLB` support depends on this file.
- Dependencies: uses helpers from `e500.h`, shadow-map operations from `e500_mmu_host.c`, SRCU/memslot APIs, and KVM one-reg/sregs interfaces.
- Integration role: this is the architectural MMU model for e500 guests, separate from host shadow insertion.
- Risks: range tracking for TLB1 (`tlb1_min_eaddr`/`max_eaddr`) is an optimization; stale bounds could hide entries from lookup if maintenance is wrong. `kvm_vcpu_ioctl_config_tlb()` remaps user pages into kernel space, so cleanup and geometry validation are security-critical.
- Study notes: distinguish guest TLB invalidation (`gtlb_arch` updates) from host shadow invalidation (`inval_gtlbe_on_host()` / `kvmppc_core_flush_tlb()`).
