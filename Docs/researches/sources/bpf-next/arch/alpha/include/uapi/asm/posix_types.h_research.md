# Research: sources/bpf-next/arch/alpha/include/uapi/asm/posix_types.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/posix_types.h`
Purpose: Alpha UAPI POSIX base types. Key symbols: `__kernel_ino_t`, `__kernel_sigset_t`. Role: foundational libc/kernel ABI type definitions. Risks/study: small but pervasive; mismatches would ripple through many syscalls.
