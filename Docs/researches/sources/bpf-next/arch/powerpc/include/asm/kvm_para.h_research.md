# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_para.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_para.h`
Paravirtual guest interface wrapper for PPC guests. It uses `is_kvm_guest()` from `kvm_guest.h`, includes the UAPI header, and implements `kvm_para_available()`, `kvm_arch_para_features()` via `epapr_hypercall0_1(KVM_HC_FEATURES)`, plus no-op hints/paused helpers. Integration role is guest-side feature discovery. Risk/study note: feature probing depends on both build-time `CONFIG_KVM_GUEST` and runtime guest detection.
