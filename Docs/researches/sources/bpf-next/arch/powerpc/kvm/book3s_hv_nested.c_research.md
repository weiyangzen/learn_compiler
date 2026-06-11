# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_nested.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_nested.c`
- Purpose: nested-HV support for classic nested guests: state marshaling, `H_ENTER_NESTED`, nested partition-table management, nested TLB invalidation emulation, shadow page-table/rmap lifecycle, and nested page fault resolution.
- Important symbols/configuration: `kvmhv_enter_nested_guest()` is the core L1→L2 transition; `nested_capabilities`, `kvmhv_nested_init()/exit()` select nestedv2 capability mode or fall back to partition-table-based nestedv1; `struct kvm_nested_guest` instances are tracked in `kvm->arch.kvm_nested_guest_idr`.
- Dependencies: PAPR hcalls (`plpar_*`), radix MMU walkers, guest memory read/write helpers, SRCU and `mmu_lock`, PATB/process table formats, and KVM memslot rmaps.
- Integration role: translates L1-visible LPIDs/PTCRs into L0 shadow LPIDs/page tables, preserves/filters HV-visible registers, and maps nested guest GPA faults into shadow PTEs backed by the L1 guest’s real mappings.
- Risks: very stateful save/restore path around `tb_offset`, `dec_expires`, transaction state, and doorbells; reference counting plus IDR preallocation/removal must not race with fault/TLB paths; shadow rmap lists deliberately keep stale entries until cleanup opportunities.
- Study notes: the page-fault path is the densest part. Follow `kvmhv_translate_addr_nested()` → `__kvmhv_nested_page_fault()` → `kvmppc_create_pte()` to understand how L2 GPA ends up mapped through L1 real memory into L0 host memory.
