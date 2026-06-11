# Research: sources/bpf-next/arch/x86/kvm/svm/nested.c

Source group: `group-000939-231462bd4703`
Grouped report: `Docs/researches/groups/group-000939-231462bd4703_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/nested.c`
- Purpose: implements AMD nested virtualization for SVM, including VMCB12 validation/caching, VMCB02 construction, nested VMRUN/VMEXIT flow, intercept routing, nested MMU setup, and userspace nested-state save/restore.
- Important symbols/configuration: `nested_svm_vmrun()`, `enter_svm_guest_mode()`, `nested_svm_vmexit()`, `nested_svm_merge_msrpm()`, `nested_vmcb02_prepare_control()/save()`, `nested_svm_check_cached_vmcb12()`, `svm_nested_ops`; Hyper-V-specific fast paths are conditionally compiled with `CONFIG_KVM_HYPERV`.
- Validation and caching: `nested_copy_vmcb_*_to_cache()` sanitizes vmcb12 fields against guest CPUID exposure, strips reserved bits, and caches both control/save areas; `nested_vmcb_check_controls()` and `nested_vmcb_check_save()` implement architectural consistency checks before nested entry.
- Execution model: L1’s vmcb12 is cached, merged with L0 state into vmcb02, then `svm_switch_vmcb()` enters guest mode; on exit, vmcb02 state is copied back into vmcb12, L1 architectural state is restored from vmcb01, MMU/TSC/LBR/APICv state is re-synchronized, and pending L2-injected events are cleared from L1 context.
- MMU/TLB integration: nested NPT gets its own MMU context via `nested_svm_init_mmu_context()`; `nested_svm_transition_tlb_flush()` intentionally forces MMU sync and local TLB flushes on transitions; CR3 loading uses `nested_svm_load_cr3()` with PDPTR revalidation for shadow paging cases.
- Intercept handling: `nested_vmcb02_recalc_intercepts()` merges vmcb01 and vmcb12 intercepts while honoring special cases like virtual interrupt masking and virtual VMLOAD/VMSAVE; runtime exit routing uses `nested_svm_exit_special()`, `nested_svm_intercept()`, and `nested_svm_exit_handled()`.
- Userspace ABI role: `svm_get_nested_state()` and `svm_set_nested_state()` expose SVM nested state through `KVM_GET/SET_NESTED_STATE`, including vmcb12 control/save payloads and `KVM_STATE_NESTED_*` flags.
- Dependencies: central consumer of SVM core helpers, MMU code, LAPIC/event injection, Hyper-V enlightened VMCB fields, CPUID feature gating, and tracepoints.
- Risks: many invariants depend on exact dirty-bit semantics and split ownership between vmcb01/vmcb02/vmcb12; MSRPM merging only patches a curated set of offsets, so correctness depends on the “possible pass-through MSR” list staying accurate; nested event blocking rules are subtle and easy to regress.
- Study notes: track three state containers separately: vmcb01 = L1 host context, vmcb12 cache = L1’s desired L2 state, vmcb02 = runnable merged hardware state. The comments around interrupt masking, NextRIP, bus lock counters, and nested Hyper-V enlightenments are especially important.
