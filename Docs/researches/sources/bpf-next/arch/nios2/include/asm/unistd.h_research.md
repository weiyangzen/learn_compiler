# Research: sources/bpf-next/arch/nios2/include/asm/unistd.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/unistd.h`
Purpose: arch syscall feature flags layered on UAPI syscall numbers. It includes `uapi/asm/unistd.h` and sets `__ARCH_WANT_STAT64` and `__ARCH_WANT_SET_GET_RLIMIT`. Integration role: steers generic syscall header generation/selection.
