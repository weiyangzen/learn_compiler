# Research: sources/bpf-next/arch/arm64/kvm/nested.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/nested.c`
Purpose: arm64 KVM nested-virtualization core for guest EL2, including shadow stage-2 MMU management, guest stage-2 software walks, VNCR_EL2 handling, nested TLBI propagation, and nested-visible sysreg sanitization.

Important symbols/configuration:
- `struct vncr_tlb`: per-vCPU pseudo-TLB for guest `VNCR_EL2` VA->IPA->HPA tracking plus cached S1 walk metadata.
- `S2_MMU_PER_VCPU`: shadow S2 MMU pool sizing policy.
- `kvm_vcpu_init_nested()`: allocates `vncr_array` and grows `kvm->arch.nested_mmus`, fixing `pgt->mmu` back-pointers after reallocation.
- `walk_nested_s2_pgd()`, `vtcr_to_walk_info()`, `kvm_walk_nested_s2()`: software walk of the guest’s stage-2 tables from `VTCR_EL2`/`VTTBR_EL2`.
- `lookup_s2_mmu()`, `get_s2_mmu_nested()`: runtime selection/reuse of shadow S2 contexts keyed by VMID/VTTBR/VTCR and `HCR_EL2.VM`.
- VNCR path: `kvm_translate_vncr()`, `kvm_handle_vncr_abort()`, `kvm_map_l1_vncr()`, `invalidate_vncr*()`.
- Nested sysreg/feature limiting: `limit_nv_id_reg()`, `kvm_init_nv_sysregs()`.

Dependencies/integration:
- Heavy use of arm64 KVM MMU/sysreg helpers, guest memory accessors, TLBI decoding, and debugfs hooks from `ptdump.c`.
- Integrates with vCPU load/put (`kvm_vcpu_load_hw_mmu()`, `kvm_vcpu_put_hw_mmu()`), request processing (`check_nested_vcpu_requests()`), and permission-fault forwarding (`kvm_s2_handle_perm_fault()`).

Risks:
- Concurrency is subtle: many paths require `mmu_lock`, `srcu`, or both; `pending_unmap` and `refcnt` coordination is easy to break.
- `kvrealloc()` of `nested_mmus` requires repairing `pgt->mmu` pointers.
- VNCR write-only/POE cases are explicitly incomplete or hacked around.
- FEAT_NV2 architectural quirks force extra hwstate sync/flush logic.

Study notes:
- Read in three slices: shadow S2 pool management, guest S2 walk/TLBI, then VNCR pseudo-TLB.
- Comments around FEAT_NV2, TLBI scope, and VNCR lifecycle are high-signal design notes.
