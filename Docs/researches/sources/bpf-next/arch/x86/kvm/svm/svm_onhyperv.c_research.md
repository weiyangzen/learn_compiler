# Research: sources/bpf-next/arch/x86/kvm/svm/svm_onhyperv.c

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/svm_onhyperv.c`
- Purpose: enables SVM-specific optimizations when KVM itself runs as an L1 hypervisor on Hyper-V.
- Main logic is in `svm_hv_hardware_setup()`. It conditionally rewires `svm_x86_ops.flush_remote_tlbs` and `flush_remote_tlbs_range` to Hyper-V implementations when enlightened nested NPT TLB flush is available, and sets `enable_l2_tlb_flush` when Hyper-V direct flush is available.
- `svm_hv_enable_l2_tlb_flush()` programs the per-vCPU `hv_vmcb_enlightenments` area in the active VMCB with `partition_assist_page`, `hv_vm_id`, and `nested_flush_hypercall`, then marks the Hyper-V nested-enlightenment dirty bit so hardware-visible state is updated.
- Dependencies: Hyper-V feature discovery via `ms_hyperv.nested_features`, VP/partition assist page helpers, SVM VMCB layout, and the KVM x86 ops table exported from `svm.c`.
- Integration role: this file is a narrow feature adapter. It does not own the run loop; it selectively swaps in Hyper-V-aware TLB flush operations and annotates VMCBs so nested runs can use Hyper-V hypercalls instead of pure SVM behavior.
- Risks: feature activation depends on both `npt_enabled` and Hyper-V capability bits. The visible code updates currently online CPUs for `directhypercall`; no CPU-hotplug follow-up is shown here, so readers should check elsewhere if later CPUs are covered.
