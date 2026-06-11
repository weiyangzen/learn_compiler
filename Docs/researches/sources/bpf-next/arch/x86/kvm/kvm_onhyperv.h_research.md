# Research: sources/bpf-next/arch/x86/kvm/kvm_onhyperv.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/kvm_onhyperv.h`
- Purpose: declarations and small helpers for Hyper-V-hosted KVM optimizations, with stubs for non-`CONFIG_HYPERV` builds.
- Important symbols/configuration: prototypes for `hv_flush_remote_tlbs_range()`, `hv_flush_remote_tlbs()`, and `hv_track_root_tdp()`; `hv_get_partition_assist_page()` lazily allocates a shared partition assist page and returns its physical address; non-Hyper-V stubs return `-EOPNOTSUPP` or no-op.
- Dependencies: depends on Hyper-V-specific types such as `struct hv_partition_assist_pg` and on KVM arch fields like `kvm->arch.hv_pa_pg`.
- Integration role: small interface layer consumed by KVM code that wants to use Hyper-V enlightened TLB-flush behavior without directly depending on Hyper-V-only implementation details.
- Risks: `hv_get_partition_assist_page()` allocates lazily without visible synchronization in this header; callers rely on broader allocation/usage discipline. Shared single-page design is explicitly a temporary/compatibility choice, not a richer per-vCPU implementation.
- Study notes: the comments explain the guest/host layering well: this is about satisfying Hyper-V TLFS requirements for L2 direct TLB flush support when KVM is the L1 hypervisor.
