# Research: sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.c`
- Purpose: host-shadow-TLB management for e500 KVM: map guest TLBE state into host TLB0/TLB1 entries, invalidate shadow entries, interact with host page tables, and handle host-side MMU notifier fallout.
- Important symbols/config: `tlbe_priv` flags drive shadow state (`E500_TLB_VALID`, `E500_TLB_BITMAP`, `E500_TLB_TLB0`, `E500_TLB_WRITABLE`); `kvmppc_e500_shadow_map()` resolves guest GPA to host PFN and derives WIMG/size; `write_stlbe()` installs shadow entries with correct TID/LPID; `kvmppc_core_flush_tlb()` drops all shadow bookkeeping. `CONFIG_KVM_BOOKE_HV` changes TID/LPID handling and enables `kvmppc_load_last_inst()`.
- Dependencies: reads host TLB geometry from SPRs, uses KVM memslots/fault-in APIs, Linux PTE walk helpers, and e500 guest TLB metadata from `e500_mmu.c`.
- Integration role: bridges guest software-managed TLB state to actual host hardware TLB entries for performance.
- Risks: many CPU-local assumptions: preemption-disabled SID allocation, IRQ-disabled `tlbwe/tlbsx`, global `host_tlb_params`, and broad flush-on-unmap behavior. Shadow sizing/alignment logic is subtle and failure-prone on large-page mappings.
- Study notes: follow the three cases separately: guest TLB0 to host TLB0, guest TLB1 to host TLB1, and guest TLB1 degraded to host TLB0 when only 4K shadowing is possible.
