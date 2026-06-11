# Research: sources/bpf-next/arch/x86/kvm/svm/hyperv.c

Source group: `group-000939-231462bd4703`
Grouped report: `Docs/researches/groups/group-000939-231462bd4703_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/hyperv.c`
- Purpose: provides one SVM-specific Hyper-V helper to synthesize a nested VMEXIT after a TLB flush hypercall/emulation point.
- Important symbols: `svm_hv_inject_synthetic_vmexit_post_tlb_flush()`, `HV_SVM_EXITCODE_ENL`, `HV_SVM_ENL_EXITCODE_TRAP_AFTER_FLUSH`, `SVM_EXIT_SW`.
- Behavior: writes a software-defined exit code and info fields into the active VMCB, then calls `nested_svm_vmexit(svm)` to reflect the event to L1.
- Dependencies: depends on Hyper-V exit-code definitions and nested-SVM exit machinery; correctness assumes AMD’s reserved software exit code matches Hyper-V expectations, enforced by `BUILD_BUG_ON`.
- Integration role: used through nested ops when Hyper-V enlightened nested flush handling wants an L2-to-L1 synthetic exit instead of a normal hardware exit.
- Risks/study notes: tiny file but ABI-sensitive; the exit code contract is cross-vendor/hypervisor interop, so any change here would need matching Hyper-V/KVM semantics.
