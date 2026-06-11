# Research: sources/bpf-next/arch/xtensa/include/asm/seccomp.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/seccomp.h`
Purpose: maps Xtensa into generic seccomp/audit. Key symbols: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`. Integration role: seccomp and audit identify Xtensa syscalls through these defines. Risks/study notes: tiny but ABI-visible to seccomp filters.
