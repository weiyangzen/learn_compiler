# Research: sources/bpf-next/arch/x86/kvm/kvm_onhyperv.c

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/kvm_onhyperv.c`
- Purpose: Hyper-V-aware optimizations for KVM when KVM itself runs as an L1 hypervisor on Hyper-V, focused on remote TLB flush acceleration.
- Important symbols/configuration: `hv_flush_remote_tlbs_range()` / `hv_flush_remote_tlbs()` call Hyper-V guest-mapping flush hypercalls; `__hv_flush_remote_tlbs_range()` tracks whether all vCPUs share a common valid root TDP and flushes either one common root or all observed roots; `hv_track_root_tdp()` updates per-vCPU and VM-wide tracked roots for that optimization.
- Dependencies: relies on Hyper-V kernel helpers from `<asm/mshyperv.h>`, KVM root-TDP state in `struct kvm_arch` / `struct kvm_vcpu_arch`, and the active x86 backend’s `flush_remote_tlbs` hook.
- Integration role: optional optimization path used when KVM delegates remote guest-mapping invalidation to Hyper-V instead of using KVM’s normal host-side shootdown strategy.
- Risks: correctness depends on conservative handling of root convergence. The code intentionally invalidates the shared-root optimization when vCPUs diverge. Locking around `hv_root_tdp_lock` is critical because roots can change while flushes are being issued.
- Study notes: the performance idea is simple: cache a VM-wide common root TDP when possible so Hyper-V flushes do not need to iterate every vCPU’s root.
