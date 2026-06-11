# Research: sources/bpf-next/arch/parisc/include/asm/compat_ucontext.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/compat_ucontext.h`
Defines 32-bit `ucontext` as seen from a 64-bit kernel, including an explicit pad before `compat_sigcontext`. Integration is with signal delivery/return; the inline FIXME highlights alignment sensitivity.
