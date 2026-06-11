# Research: sources/bpf-next/include/uapi/linux/kvm_para.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/kvm_para.h`
- Purpose: paravirtual guest-side hypercall/feature header for KVM guests, not the `/dev/kvm` management ABI.
- Important symbols: `KVM_ENOSYS`/`KVM_EFAULT`-style return codes and hypercall numbers `KVM_HC_*` such as `FEATURES`, `KICK_CPU`, `CLOCK_PAIRING`, `SEND_IPI`, `MAP_GPA_RANGE`.
- Dependencies/configuration: delegates architecture-specific calling convention and feature discovery to `asm/kvm_para.h`.
- Integration role: used by guest kernels/libc-side low-level code to issue KVM hypercalls in an arch-correct way.
- Risks: the numeric hypercall IDs are generic, but actual invocation and availability are arch-specific; callers must not assume presence without `kvm_para_available` / arch feature checks.
- Study notes: read this together with the matching `asm/kvm_para.h`; this file is the cross-arch number registry, not the implementation detail.
