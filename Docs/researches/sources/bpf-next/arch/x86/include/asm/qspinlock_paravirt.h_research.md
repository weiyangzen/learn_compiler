# Research: sources/bpf-next/arch/x86/include/asm/qspinlock_paravirt.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/qspinlock_paravirt.h`
- Paravirtual queued-spin unlock support. Declares slowpath unlock and provides an optimized 64-bit assembly thunk/body for `__pv_queued_spin_unlock`, with 32-bit falling back to a normal thunk declaration.
- Tight integration with IBT, thunk generation, and `.spinlock.text` placement. Risk: assembly/ABI coupling is high; comments document exact register contracts and generated C equivalent, which are essential study material.
