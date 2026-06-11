# Research: sources/bpf-next/arch/sh/include/asm/user.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/user.h`
- Purpose/key symbols: SH core-dump/user struct ABI. Defines `user_fpu_struct` and `struct user` containing full `pt_regs`, FPU state, segment sizes, start addresses, signal, and command name.
- Dependencies/integration/risks: Directly affects core file layout expected by GDB and related tooling. ABI stability here matters.
