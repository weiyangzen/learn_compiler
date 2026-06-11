# Research: sources/bpf-next/arch/riscv/include/asm/bitops.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/bitops.h`
Supplies bit-scan and atomic bit operations, optionally accelerated by ZBB for `ffs/fls/__ffs/__fls`, and AMO-based set/clear/change bit primitives with ordered lock/unlock variants. Dependencies include `barrier.h`, `bitsperlong.h`, `arch_hweight.h`, and alternatives/hwcap; major risks are ordering assumptions on non-lock variants and correct AQ/RL usage on lock helpers.
