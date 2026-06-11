# Research: sources/bpf-next/arch/x86/include/asm/rqspinlock.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/rqspinlock.h`
- Paravirt-aware resilient queued/TAS spinlock glue. Declares `virt_spin_lock_key`, chooses `rqspinlock_t`, and provides `resilient_virt_spin_lock_enabled()` / `resilient_virt_spin_lock()`.
- Integration is optional spinlock virtualization path; generic implementation is included afterward. Risk is config layering: semantics differ depending on both `CONFIG_PARAVIRT` and `CONFIG_QUEUED_SPINLOCKS`.
