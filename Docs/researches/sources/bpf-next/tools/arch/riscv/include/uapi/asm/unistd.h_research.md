# Research: sources/bpf-next/tools/arch/riscv/include/uapi/asm/unistd.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/unistd.h`
- Purpose: RISC-V syscall feature-selection plus arch-specific icache flush syscall exposure.
- Important symbols and deps: optional `__ARCH_WANT_*` under `__LP64__`, inclusion of `asm-generic/unistd.h`, and explicit definition/declaration of `__NR_riscv_flush_icache`.
- Integration/risk/study notes: the long comment explains why `fence.i` alone is insufficient under Linux scheduling; that syscall rationale is the main study point.
