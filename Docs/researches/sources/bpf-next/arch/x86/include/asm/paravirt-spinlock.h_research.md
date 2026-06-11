# Research: sources/bpf-next/arch/x86/include/asm/paravirt-spinlock.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/paravirt-spinlock.h`
Defines paravirtual spinlock operations via `struct pv_lock_ops`, wrapper inlines like `pv_queued_spin_lock_slowpath()`, `pv_queued_spin_unlock()`, `vcpu_is_preempted()`, and the `virt_spin_lock()` TAS fallback guarded by `virt_spin_lock_key`. Depends on `PVOP_*` macros, `qspinlock`, static keys, and paravirt feature bits (`PVUNLOCK`, `VCPUPREEMPT`). Integration role: substitutes lock slowpaths in guests to reduce lock-holder preemption pathologies. Risk: native and PV paths are mixed via alternatives/static keys, so incorrect feature setup changes locking semantics, not just performance.
