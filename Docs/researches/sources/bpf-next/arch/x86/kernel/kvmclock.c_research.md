# Research: sources/bpf-next/arch/x86/kernel/kvmclock.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kvmclock.c`
- Purpose: KVM paravirtual clocksource and sched_clock implementation, plus wallclock and per-CPU pvclock registration.
- Key symbols/config: early params `no-kvmclock` and `no-kvmclock-vsyscall`; decrypted/static `hv_clock_boot`, `wall_clock`, dynamic `hvclock_mem`; `kvm_clock_read()`, `kvm_sched_clock_read()`, `kvm_register_clock()`, `kvmclock_disable()`, `kvmclock_setup_percpu()`, `kvmclock_init()`.
- Dependencies/integration: uses KVM clocksource feature MSRs, pvclock helpers, VDSO/vclock selection, CPU hotplug setup, memory-decryption APIs for shared pages, and x86 platform calibration hooks.
- Risks/study notes: clock memory shared with hypervisor must be decrypted; VDSO pvcclock mode is enabled only when CPU0 data exists and TSC stability is advertised; if host exposes invariant TSC, KVM clocksource rating is lowered so native TSC can win.
