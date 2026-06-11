# Research: sources/bpf-next/arch/mips/kvm/entry.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/entry.c`
- Purpose: runtime code generator for guest entry, guest exit, exception vectors, and TLB refill handlers using UASM.
- Important symbols/config: scratch-register selection via `kvm_mips_entry_setup()`, builders `kvm_mips_build_vcpu_run()`, `kvm_mips_build_enter_guest()`, `kvm_mips_build_tlb_refill_exception()`, `kvm_mips_build_exception()`, `kvm_mips_build_exit()`, `kvm_mips_build_ret_to_guest()/host()`.
- Dependencies/integration: depends on CPU feature flags (`cpu_has_guestid`, `cpu_has_badinstr`, `cpu_has_htw`, `raw_cpu_has_fpu`, `cpu_has_msa`), UASM emitters, TLB miss setup helpers, and layout of `struct kvm_vcpu_arch` / `struct pt_regs`.
- Risks/study notes: this file hard-codes control-register choreography for EBase, GuestCtl, ASID/GuestID, scratch registers, and aux state save/restore. Offset changes in struct layouts or hazard ordering errors can be catastrophic and architecture-specific.
