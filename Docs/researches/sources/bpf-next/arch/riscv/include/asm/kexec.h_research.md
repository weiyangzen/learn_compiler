# Research: sources/bpf-next/arch/riscv/include/asm/kexec.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kexec.h`
Defines kexec/kdump memory limits, crash register save setup, arch-specific `kimage_arch`, relocation blob symbols, and file-loader hooks. This is binary handoff infrastructure; ABI-relevant parts are the relocation entry points and the expectation that `struct pt_regs` snapshots are accurate during crash transitions.
