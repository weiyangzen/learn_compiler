# Research: sources/bpf-next/arch/arc/include/asm/smp.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/smp.h`
ARC SMP API surface and fallback atomic-ops locking policy. Under `CONFIG_SMP` it declares IPI, secondary boot, and platform SMP callbacks; independently, it defines `atomic_ops_lock/unlock` for non-LLSC systems using IRQ disable and optionally a global spinlock. Integration role is both SMP bring-up and the hidden lock backend for atomic/cmpxchg fallbacks. Risk: cyclic-dependency workaround means low-level locking semantics are spread across headers.
