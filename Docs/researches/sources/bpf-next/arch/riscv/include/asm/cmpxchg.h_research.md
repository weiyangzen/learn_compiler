# Research: sources/bpf-next/arch/riscv/include/asm/cmpxchg.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cmpxchg.h`
Large core header implementing `xchg`, `cmpxchg`, 128-bit cmpxchg (with ZACAS on RV64), and `__cmpwait` using ZAWRS, with optimized ZABHA/ZACAS byte/halfword fast paths and LR/SC fallbacks otherwise. Dependencies are extensive (`alternative-macros.h`, `fence.h`, `hwcap.h`, `insn-def.h`, `cpufeature-macros.h`, `processor.h`, `errata_list.h`); study focus should be size-dispatched code paths, fence placement for acquire/release/full ordering, and masked subword emulation via 32-bit aligned LR/SC loops.
