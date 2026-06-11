# Research: sources/bpf-next/arch/x86/xen/smp_pv.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/smp_pv.c`
Purpose: full Xen PV SMP implementation: CPU bringup, hotplug, PV interrupt setup, topology spoofing, and PV `smp_ops`.
Key pieces: boot path `cpu_bringup()`/`cpu_bringup_and_idle()`; per-CPU IRQ work and PMU IRQ binding; AP context init in `cpu_initialize_context()` and `xen_pv_kick_ap()`; hotplug paths `xen_pv_cpu_disable()`/`die()`/`play_dead()`; global init in `xen_smp_init()`.
Integration/risk/study: tightly coupled to Xen VCPU hypercalls, trap table copy, PV time/syscall/PMU setup, and Linux CPU-hotplug state; fragile areas are low-level guest context fields, readonly GDT handling, and synchronization around `xen_cpu_initialized_map`.
