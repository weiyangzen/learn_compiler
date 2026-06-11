# Research: sources/bpf-next/arch/x86/kvm/svm/hyperv.h

Source group: `group-000939-231462bd4703`
Grouped report: `Docs/researches/groups/group-000939-231462bd4703_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/hyperv.h`
- Purpose: defines SVM-side Hyper-V/nested-Hyper-V helpers, mostly as inline adapters around nested VMCB enlightenment state.
- Important symbols/configuration: `nested_svm_hv_update_vm_vp_ids()`, `nested_svm_l2_tlb_flush_enabled()`, `nested_svm_is_l2_tlb_flush_hcall()`, and the `CONFIG_KVM_HYPERV` stubs.
- Core logic: copies `partition_assist_page`, `hv_vm_id`, and `hv_vp_id` from `svm->nested.ctl.hv_enlightenments` into per-vCPU Hyper-V state; checks whether nested flush hypercalls are enabled by both the enlightened VMCB control bits and the VP assist page feature bits.
- Dependencies: requires `asm/mshyperv.h`, common x86 KVM Hyper-V helpers (`../hyperv.h`), and SVM nested state definitions from `svm.h`.
- Integration role: bridges SVM nested execution with generic Hyper-V code, and lets `nested.c` ask “is this VMMCALL really a Hyper-V L2 TLB flush hypercall?”
- Risks/study notes: behavior changes materially under `CONFIG_KVM_HYPERV`; the stubbed-out `false`/no-op paths are part of the compile-time API surface, so callers can remain unconditional.
