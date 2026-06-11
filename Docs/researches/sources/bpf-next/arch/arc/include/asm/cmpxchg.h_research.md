# Research: sources/bpf-next/arch/arc/include/asm/cmpxchg.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/cmpxchg.h`
Implements ARC `cmpxchg`/`xchg`, using LL/SC if available and spinlock/IRQ serialization otherwise. It special-cases 1-byte cmpxchg through `cmpxchg_emu_u8`, supports 4-byte native cmpxchg, and uses `ex` for exchange. Risks: the `__arch_xchg` macro appears to return `_val_` although the asm operand is named `val`, which is suspicious and worth verifying in the broader tree; correctness also depends on mixed use with non-LLSC code paths.
