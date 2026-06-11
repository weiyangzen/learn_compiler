# Research: sources/bpf-next/arch/x86/hyperv/hv_spinlock.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_spinlock.c`
- Purpose: Hyper-V paravirtual queued spinlock integration.
- Important symbols/config: `hv_qlock_kick()`, `hv_qlock_wait()`, `hv_vcpu_is_preempted()`, `hv_init_spinlocks()`, boot param `hv_nopvspin`.
- Dependencies/integration: wires into `pv_ops_lock`, uses APIC IPIs and `HV_X64_MSR_GUEST_IDLE` to hint the hypervisor that a waiting vCPU may sleep until kicked.
- Risks/study notes: `hv_qlock_wait()` must disable interrupts around the lock-state check and guest-idle MSR read to avoid a lost-wakeup race. Hyper-V currently provides no vCPU-preempted query.
