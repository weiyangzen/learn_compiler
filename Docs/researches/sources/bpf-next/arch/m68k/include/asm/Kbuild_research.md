# Research: sources/bpf-next/arch/m68k/include/asm/Kbuild

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/Kbuild`
- Build metadata for `arch/m68k/include/asm`: `generated-y += syscall_table.h` marks an architecture-generated header, while `generic-y` reuses shared asm headers such as `extable.h`, `spinlock.h`, and `text-patching.h`.
- Integration role is purely Kbuild-side include plumbing; study note is that this file tells you which asm headers are architecture-owned versus inherited from generic infrastructure.
