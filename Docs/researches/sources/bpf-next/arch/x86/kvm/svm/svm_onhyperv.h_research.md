# Research: sources/bpf-next/arch/x86/kvm/svm/svm_onhyperv.h

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/svm_onhyperv.h`
- Purpose: conditional Hyper-V support shim for SVM. It provides inline helpers when `CONFIG_HYPERV` is enabled and no-op fallbacks otherwise.
- Important helpers: `svm_hv_is_enlightened_tlb_enabled()`, `svm_hv_init_vmcb()`, `svm_hv_vmcb_dirty_nested_enlightenments()`, and `svm_hv_update_vp_id()`. These manage the `hv_vmcb_enlightenments` block embedded in `vmcb->control.reserved_sw`.
- `svm_hv_init_vmcb()` is ABI/layout sensitive: `BUILD_BUG_ON` asserts that the Hyper-V enlightenment struct exactly overlays `reserved_sw`. It also pre-enables `enlightened_npt_tlb` and `msr_bitmap` flags based on host Hyper-V capabilities.
- Integration role: `svm.c` uses these helpers during VMCB initialization, MSR bitmap changes, VPID updates before guest entry, and Hyper-V-aware TLB handling. This header keeps those call sites cheap and compile-time gated.
- Risks: correctness depends on the VMCB control-area layout and dirty-bit discipline (`HV_VMCB_NESTED_ENLIGHTENMENTS`). Missing a dirty mark would make enlightenment state stale in hardware even though software state looks updated.
- Study notes: this file is intentionally tiny; read it together with `svm_onhyperv.c` and the `svm.c` call sites (`svm_hv_init_vmcb`, `svm_hv_update_vp_id`, `svm_hv_is_enlightened_tlb_enabled`) to see the full feature path.
