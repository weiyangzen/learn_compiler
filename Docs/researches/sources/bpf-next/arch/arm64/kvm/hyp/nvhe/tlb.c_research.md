# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/tlb.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/tlb.c`
- Purpose: TLB and VM context invalidation helpers that can temporarily switch EL2 into another VMID context safely.
- Important symbols/config: `enter_vmid_context()`/`exit_vmid_context()` manage stage-2 context switches and speculative-AT workarounds; exported helpers are `__kvm_tlb_flush_vmid_ipa*()`, `__kvm_tlb_flush_vmid_range()`, `__kvm_tlb_flush_vmid()`, `__kvm_flush_cpu_context()`, `__kvm_flush_vm_context()`.
- Dependencies/integration: called from host hypercall handlers and memory-management paths; depends on current host/guest context in `kvm_host_data` and on `host_mmu`.
- Risks/study notes: barrier strength (`ish` vs `nsh`) is deliberate and tied to invalidation scope; switching VMIDs out of context is subtle on CPUs with speculative AT errata because EL1 walks must be suppressed before swapping `VTTBR_EL2`.
