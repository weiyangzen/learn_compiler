# Research: sources/bpf-next/arch/riscv/include/asm/arch_hweight.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/arch_hweight.h`
Implements arch popcount helpers with runtime dispatch to ZBB `cpop/cpopw` instructions, falling back to software hweight helpers when ISA/toolchain support is absent. Important symbols are `CPOPW`, `__arch_hweight{8,16,32,64}`, and `riscv_has_extension_likely(RISCV_ISA_EXT_ZBB)`; the study point is that support is gated both by Kconfig/toolchain and runtime feature detection.
