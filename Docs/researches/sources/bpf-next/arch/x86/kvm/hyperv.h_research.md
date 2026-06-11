# Research: sources/bpf-next/arch/x86/kvm/hyperv.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/hyperv.h`
- Purpose: public KVM-internal Hyper-V interface for x86. It exposes helper accessors, feature constants, stubs for non-`CONFIG_KVM_HYPERV` builds, and entry points used by the rest of KVM.
- Important symbols/configuration: `to_kvm_hv()`, `to_hv_vcpu()`, `to_hv_synic()`, `to_hv_stimer()` map generic KVM objects to Hyper-V state; `kvm_hv_hypercall_enabled()` checks guest ABI enablement via CPUID plus `hv_guest_os_id`; `kvm_hv_invtsc_suppressed()` captures the subtle invariant-TSC exposure rule tied to `HV_X64_MSR_TSC_INVARIANT_CONTROL`; `kvm_hv_get_tlb_flush_fifo()` and `kvm_hv_nested_transtion_tlb_flush()` support Hyper-V nested TLB flush queues.
- Dependencies: depends on `linux/kvm_host.h`, `x86.h`, and the internal `struct kvm[_vcpu]_hv*` layouts defined elsewhere. Many inline helpers assume the allocation/init contract enforced in `hyperv.c`.
- Integration role: central include for other x86 KVM codepaths that need to ask “is Hyper-V enabled?”, access SynIC/vector state, purge queued Hyper-V TLB flushes, or invoke Hyper-V initialization/teardown/CPUID/MSR/hypercall services.
- Risks: most helpers assume `to_hv_vcpu(vcpu)` may be `NULL`; call sites must respect that. The `hv_stimer_to_vcpu()` container math relies on `stimer->index` being valid and preserved. The non-`CONFIG_KVM_HYPERV` stub section must remain behaviorally safe because generic KVM code includes this header unconditionally.
- Study notes: this header is a good map of Hyper-V feature boundaries: MSR/hypercall core, SynIC/timers, TSC page, CPUID enforcement, eventfd ioctl, and nested TLB flush plumbing.
