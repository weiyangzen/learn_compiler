# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/tlb.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/tlb.c`
- Purpose: VHE EL2 implementations of VMID-scoped TLB invalidation and nested TLBI emulation.
- Important symbols: `enter_vmid_context()` / `exit_vmid_context()` temporarily switch EL2 from host view into the target guest VMID context by loading stage-2, clearing `HCR_TGE`, and applying erratum workarounds; `__kvm_tlb_flush_vmid_*()` provide IPA/range/full flushes; `__kvm_tlbi_s1e2()` emulates trapped guest EL2 stage-1 TLBI ops.
- Dependencies: KVM hyp helpers, `asm/tlbflush.h`, current running VCPU lookup, feature checks for speculative AT errata, and raw TLBI macros like `__tlbi_level()`/`__flush_s2_tlb_range_op()`.
- Integration role: backend called from stage-2 page-table update paths and VHE trap emulation to ensure guest-visible TLB maintenance occurs with the correct VMID and EL1/EL0 target semantics.
- Risks: ordering is critical: the code deliberately sequences `dsb`, TLBI, stage-1 invalidation, sync, and `isb`. Wrong `TGE` handling or missing stage-2 reloads would invalidate the wrong context or miss guest TLBs.
- Study notes: the core idea is that under VHE, normal TLBI instructions target EL2/EL0, so the hypervisor temporarily reconfigures itself to make them hit guest EL1/EL0 instead.
