# Research: sources/bpf-next/arch/x86/kvm/svm/svm.h

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/svm.h`
- Purpose: SVM-private type and helper header. It defines the in-memory model for SVM VMs/vCPUs, cached VMCB state, SEV state, nested state, intercept helpers, MSRPM helpers, and the external surface used by `svm.c`, `nested.c`, `avic.c`, `sev.c`, and entry assembly.
- Important symbols: `struct kvm_svm`, `struct vcpu_svm`, `struct svm_nested_state`, `struct vcpu_sev_es_state`, `struct svm_cpu_data`, and `struct kvm_vmcb_info`. These are the primary containers for VM-wide AVIC/SEV state, active/current VMCBs, nested merge state, and per-CPU SVM bookkeeping.
- VMCB dirty tracking is codified here via `enum { VMCB_* }`, `VMCB_ALL_CLEAN_MASK`, `VMCB_ALWAYS_DIRTY_MASK`, and helpers like `vmcb_mark_dirty()`, `vmcb_mark_all_clean()`, and `svm_mark_intercepts_dirty()`. This is critical to how `svm.c` minimizes VMCB writes.
- Inline helpers expose hardware-facing semantics: GIF/vGIF (`enable_gif()`, `disable_gif()`, `gif_set()`), vNMI enablement, intercept bit twiddling, SEV guest classification, page-address conversions with SME/SEV bits, and MSRPM bit addressing (`svm_msrpm_bit_nr()` plus generated read/write helpers).
- Dependencies: Linux/KVM core types, `asm/svm.h`, `asm/sev-common.h`, CPUID/cache-reg helpers, and optional `CONFIG_KVM_AMD_SEV` / `CONFIG_HYPERV` branches. Many functions are stubbed when SEV is disabled, so compile-time configuration materially changes behavior and call graphs.
- Risks: the header encodes several subtle invariants in comments, especially that nested cached save state is not always live, that `CR3` is lazily synchronized, and that dirty/intercept propagation to `vmcb02` must happen when L2 is active. Errors here would be silent state-corruption bugs, not simple functional regressions.
- Study notes: treat this file as the schema for `svm.c`. Understanding `vcpu_svm` fields such as `soft_int_*`, `nmi_*`, `guest_state_loaded`, `avic_irq_window`, and nested `ctl/save` caches makes the larger control flow in `svm.c` much easier to follow.
