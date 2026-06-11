# Research: sources/bpf-next/tools/arch/loongarch/include/uapi/asm/unistd.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/loongarch/include/uapi/asm/unistd.h`
- Purpose: minimal LoongArch syscall feature-selection header.
- Important symbols and deps: sets `__ARCH_WANT_SYS_CLONE`, then includes `asm-generic/unistd.h`.
- Integration/risk/study notes: very small surface; behavior is inherited almost entirely from generic syscall definitions.
