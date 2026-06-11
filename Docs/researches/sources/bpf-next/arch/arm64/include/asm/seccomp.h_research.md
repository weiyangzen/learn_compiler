# Research: sources/bpf-next/arch/arm64/include/asm/seccomp.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/seccomp.h`
Purpose: seccomp architecture metadata for native and compat syscall spaces. It maps compat read/write/exit/sigreturn syscall numbers and defines `SECCOMP_ARCH_*` constants for audit. Integration: seccomp filter ABI surface; risk is only cross-ABI syscall-number correctness.
