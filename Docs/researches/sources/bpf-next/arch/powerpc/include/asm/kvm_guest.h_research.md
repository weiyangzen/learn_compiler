# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_guest.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_guest.h`
Tiny guest-detection header. With `CONFIG_PPC_PSERIES` or `CONFIG_KVM_GUEST`, it declares a static key `kvm_guest`, `is_kvm_guest()`, and `check_kvm_guest()`; otherwise it compiles to constant false/zero. Integration role is fast paravirtual guest detection for PPC paths. Risk/study note: static-key gating makes this cheap at runtime, but code must still handle the compile-time stub case.
