# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_host.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_host.h`
Primary LoongArch KVM architecture header. It defines VM/VCPU stats, memory-slot arch flags, host context save area, `kvm_arch` VM state, CSR shadow storage, vCPU architectural state (`gprs`, CSR/FPU/LBT, timers, IRQ/exception pending bits, cpucfg, PV steal-time cache), KVM request bits, feature flags, and many core helper declarations. This is the integration center for KVM MMU, interrupt controllers, timers, PMU, and world switch; study it first when tracing any KVM path.
