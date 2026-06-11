# Research: sources/bpf-next/arch/x86/kernel/kvm.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kvm.c`
- Purpose: core x86 KVM guest/paravirt support: async PF, PV EOI, steal time, PV IPIs/TLB flush/yield, reboot/suspend hooks, SEV migration, spinlocks, and hypervisor registration.
- Key symbols/config: early params `no-kvmapf` and `no-steal-acc`; per-CPU `apf_reason`, `steal_time`, `kvm_apic_eoi`; async PF queueing via `kvm_async_pf_task_wait_schedule()` and `kvm_async_pf_task_wake()`; CPU lifecycle hooks `kvm_guest_cpu_init()`/`kvm_guest_cpu_offline()`; feature detection helpers; hypervisor descriptor `x86_hyper_kvm`.
- Dependencies/integration: extensive ties to KVM CPUID features/MSRs/hypercalls, APIC callbacks, syscore, CPU hotplug, cpuhp cpumasks, SEV/TDX memory-encryption paths, crash kernel hooks, haltpoll, and paravirt static keys.
- Risks/study notes: async PF path panics if host injects faults in IRQ-off or kernel mode; dummy wake tokens handle races between wakeup interrupt and fault handling; PV optimizations are selectively disabled for realtime hints, single-CPU guests, MWAIT presence, or missing steal-time support.
