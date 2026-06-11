# Research: sources/bpf-next/arch/mips/include/asm/unistd.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/unistd.h`
- MIPS syscall namespace and arch feature-selection header.
- Important symbols: syscall base numbers for O32/N64/N32, `NR_syscalls` selection by config, and `__ARCH_WANT_*` feature knobs that shape generic syscall exposure.
- Study note: this is part build/config and part ABI definition; wrong base values would desynchronize syscall tables and userspace numbering.
