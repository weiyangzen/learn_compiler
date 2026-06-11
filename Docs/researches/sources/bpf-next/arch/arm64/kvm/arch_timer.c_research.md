# Research: sources/bpf-next/arch/arm64/kvm/arch_timer.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kvm/arch_timer.c`
Purpose: full architected-timer virtualization for arm64 KVM. Important symbols include `get_timer_map()`, `kvm_timer_should_fire()`, `timer_save_state()`/`timer_restore_state()`, `kvm_timer_vcpu_load()`/`put()`, `kvm_arm_timer_read_sysreg()`/`write_sysreg()`, `kvm_timer_enable()`, `kvm_timer_hyp_init()`, and the VM/vCPU init/reset and IRQ-domain plumbing; the file handles direct vs emulated timers, nested/VHE/NV cases, host IRQ routing, hrtimer-based emulation, VGIC injection, user-irqchip synchronization, and VM-wide counter offsets. Dependencies are broad: arm arch timer/timecounter APIs, VGIC and IRQ domains/chips, KVM sysreg storage, cpufeature/errata handling (`ECV`, `CNTPOFF`, broken `CNTVOFF_EL2`), hrtimers, and nested-virtualization state. Risks are high because guest time correctness depends on many conditional paths: offset handling differs for physical vs virtual timers, nested NV2 without ECV is explicitly low-quality emulation, PPI validation happens late, and mistakes in save/restore or trap configuration can skew guest time or lose timer interrupts.
