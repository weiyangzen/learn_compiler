# Research: sources/bpf-next/arch/microblaze/include/asm/seccomp.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/seccomp.h`
Purpose: seccomp arch glue. It maps `__NR_seccomp_sigreturn` to `__NR_sigreturn` and otherwise defers to generic seccomp definitions.
