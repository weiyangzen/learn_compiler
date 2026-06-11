# Research: sources/bpf-next/arch/m68k/include/asm/cmpxchg.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/cmpxchg.h`
- Implements `arch_xchg` and `arch_cmpxchg` using either CAS instructions (`CONFIG_RMW_INSNS`) or local IRQ exclusion, plus generic local 64-bit cmpxchg glue.
- Integration role is the primitive layer used by atomics, locks, and generic cmpxchg helpers. Study note: invalid operand sizes are routed to external error helpers, so size checking is deferred until compile/runtime rather than fully macro-guarded.
