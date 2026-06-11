# Research: sources/bpf-next/arch/loongarch/kvm/vcpu.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/kvm/vcpu.c`
- Purpose: main LoongArch KVM vCPU implementation covering run-loop entry/exit, CSR/CPUCFG register ioctls, PMU/FPU/LSX/LASX/LBT ownership, stolen time PV support, interrupt injection, and vCPU create/load/put/destroy paths.
- Important symbols/config: `kvm_vcpu_stats_desc/header` expose vCPU stats ABI; `kvm_pre_enter_guest()` and `kvm_handle_exit()` are the core scheduler/guest transition loop; `_kvm_getcsr/_kvm_setcsr`, `kvm_get/set_one_reg()`, and device-attr handlers define the userspace control ABI.
- Dependencies/integration: tightly coupled to LoongArch CSR helpers, KVM core request bits (`KVM_REQ_*`), tracepoints from `trace.h`, timer helpers, PV steal-time structures, and arch-specific FPU/LBT save-restore routines. `kvm_arch_vcpu_ioctl_run()` hands off to `kvm_loongarch_ops->enter_guest`.
- Risks: many paths depend on precise IRQ/preemption state and `aux_inuse` bookkeeping; PMU/FPU ownership bugs would corrupt host or guest state; `unsafe_put_user/get_user` stolen-time updates rely on valid memslot cache and careful versioning; CPUID/CPUCFG validation is stateful and forbids some runtime changes.
- Study notes: follow the lifecycle in order: create/load/pre-enter/enter_guest/handle_exit/put/destroy. The CSR path distinguishes software shadow CSR state from live hardware CSR state via `KVM_LARCH_HWCSR_USABLE` and `KVM_LARCH_SWCSR_LATEST`.
